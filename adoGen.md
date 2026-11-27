Je te propose une implémentation en C# avec ASP.NET Core et ADO.NET (`Microsoft.Data.SqlClient`), sans ORM pour cette partie.

L'idée est de laisser SQL Server gérer toute la logique sensible : verrou par domaine, idempotence, sélection aléatoire et attribution atomique. Le C# appelle les procédures stockées et ne reproduit pas ces règles.

On va séparer les responsabilités en trois composants :

* `NumeroRepository` : génération et lecture du résultat.

* `ImportRepository` : création et publication des lots.

* `SourceImportWorker` : orchestration de l'import quotidien.

### 1\. Modèles C#

```csharp

public sealed record GenerationRequest(
    int DomainId,
    string Prefix,
    string Perimetre,
    string IdempotenceKey
);

public sealed record NumeroGenere(
    int DomainId,
    string Prefix,
    string Perimetre,
    string Numero
);

public sealed record ImportBatchRequest(
    int DomainId,
    Guid BatchId,
    long NombreAttendu
);

public sealed record NumeroSource(
    string Prefix,
    string Perimetre,
    string Numero
);
```

### 2\. Configuration SQL

Dans `appsettings.json` :

```json

{
  "ConnectionStrings": {
    "NumerosDatabase": "Server=MON_LISTENER_SQL;Database=MaBase;Integrated Security=True;Encrypt=True;TrustServerCertificate=True;Application Name=GenerateurNumeros;"
  }
}
```

En production, privilégie l'authentification Windows ou une identité de service dédiée, avec des droits SQL limités aux procédures et opérations nécessaires.

Dépendance NuGet :

```bash
dotnet add package Microsoft.Data.SqlClient
```

### 3\. Repository de génération

La procédure `dbo.GenererNumero` s'occupe du verrou et de la transaction. Le repository ne fait qu'appeler la procédure.

### `NumeroRepository.cs`

```csharp
using Microsoft.Data.SqlClient;
using System.Data;

public sealed class NumeroRepository
{
    private readonly string _connectionString;

    public NumeroRepository(IConfiguration configuration)
    {
        _connectionString =
            configuration.GetConnectionString("NumerosDatabase")
            ?? throw new InvalidOperationException(
                "Connection string NumerosDatabase manquante.");
    }

    public async Task<NumeroGenere> GenererAsync(
        GenerationRequest request,
        CancellationToken cancellationToken = default)
    {
        ValiderRequete(request);

        await using var connection =
            new SqlConnection(_connectionString);

        await connection.OpenAsync(cancellationToken);

        await using var command = new SqlCommand(
            "dbo.GenererNumero", connection)
        {
            CommandType = CommandType.StoredProcedure,
            CommandTimeout = 30
        };

        command.Parameters.Add("@DomainId", SqlDbType.Int)
            .Value = request.DomainId;

        command.Parameters.Add("@Prefix", SqlDbType.Char, 1)
            .Value = request.Prefix;

        command.Parameters.Add("@Perimetre", SqlDbType.Char, 2)
            .Value = request.Perimetre;

        command.Parameters.Add("@IdempotenceKey", SqlDbType.NVarChar, 100)
            .Value = request.IdempotenceKey;

        await using var reader =
            await command.ExecuteReaderAsync(cancellationToken);

        if (!await reader.ReadAsync(cancellationToken))
        {
            throw new InvalidOperationException(
                "La procédure n'a retourné aucun numéro.");
        }

        return new NumeroGenere(
            reader.GetInt32(reader.GetOrdinal("DomainId")),
            reader.GetString(reader.GetOrdinal("Prefix")).Trim(),
            reader.GetString(reader.GetOrdinal("Perimetre")).Trim(),
            reader.GetString(reader.GetOrdinal("Numero")).Trim()
        );
    }

    private static void ValiderRequete(GenerationRequest request)
    {
        if (request.DomainId <= 0)
            throw new ArgumentException("DomainId invalide.");

        if (request.Prefix is null ||
            request.Prefix.Length != 1 ||
            !EstAlphanumerique(request.Prefix))
            throw new ArgumentException("Prefix invalide.");

        if (request.Perimetre is null ||
            request.Perimetre.Length != 2 ||
            !EstAlphanumerique(request.Perimetre))
            throw new ArgumentException("Perimetre invalide.");

        if (string.IsNullOrWhiteSpace(request.IdempotenceKey) ||
            request.IdempotenceKey.Length > 100)
            throw new ArgumentException("IdempotenceKey invalide.");
    }

    private static bool EstAlphanumerique(string value)
    {
        return value.All(c =>
            c is >= '0' and <= '9' or >= 'A' and <= 'Z');
    }
}
```

La validation C# évite les appels SQL inutiles. La procédure SQL conserve ses propres validations : elle reste la source de vérité.

### 4\. Repository d'import

Le chargement doit être effectué en deux phases :

* création du lot et insertion en masse des lignes ;

* publication du lot.

Je recommande une transaction pour la création du lot et le `SqlBulkCopy`, afin de ne jamais laisser un lot partiellement chargé à la suite d'une erreur d'import.

### `ImportRepository.cs`

```csharp

using Microsoft.Data.SqlClient;
using System.Data;

public sealed class ImportRepository
{
    private readonly string _connectionString;

    public ImportRepository(IConfiguration configuration)
    {
        _connectionString =
            configuration.GetConnectionString("NumerosDatabase")
            ?? throw new InvalidOperationException(
                "Connection string NumerosDatabase manquante.");
    }

    public async Task ChargerEtPublierAsync(
        int domainId,
        IEnumerable<NumeroSource> numeros,
        CancellationToken cancellationToken = default)
    {
        var lignes = numeros.ToList();

        if (domainId <= 0)
            throw new ArgumentException("DomainId invalide.");

        ValiderNumeros(lignes);

        var batchId = Guid.NewGuid();

        await ChargerLotAsync(
            domainId,
            batchId,
            lignes,
            cancellationToken);

        await PublierLotAsync(
            domainId,
            batchId,
            cancellationToken);
    }

    private async Task ChargerLotAsync(
        int domainId,
        Guid batchId,
        List<NumeroSource> numeros,
        CancellationToken cancellationToken)
    {
        await using var connection =
            new SqlConnection(_connectionString);

        await connection.OpenAsync(cancellationToken);

        await using var transaction =
            (SqlTransaction)await connection.BeginTransactionAsync(
                cancellationToken);

        try
        {
            // Création du lot.
            await using (var command = new SqlCommand(
                "dbo.CreerImportBatch",
                connection,
                transaction))
            {
                command.CommandType = CommandType.StoredProcedure;

                command.Parameters.Add("@DomainId", SqlDbType.Int)
                    .Value = domainId;

                command.Parameters.Add("@BatchId", SqlDbType.UniqueIdentifier)
                    .Value = batchId;

                command.Parameters.Add("@NombreAttendu", SqlDbType.BigInt)
                    .Value = numeros.Count;

                await command.ExecuteNonQueryAsync(cancellationToken);
            }

            // Préparation des données pour SqlBulkCopy.
            var table = ConstruireDataTable(
                domainId,
                batchId,
                numeros);

            // Insertion en masse dans la même transaction.
            using (var bulkCopy = new SqlBulkCopy(
                connection,
                SqlBulkCopyOptions.CheckConstraints |
                SqlBulkCopyOptions.TableLock,
                transaction))
            {
                bulkCopy.DestinationTableName =
                    "dbo.NumerosSourceLot";

                bulkCopy.BatchSize = 5000;
                bulkCopy.BulkCopyTimeout = 120;

                bulkCopy.ColumnMappings.Add(
                    "DomainId", "DomainId");

                bulkCopy.ColumnMappings.Add(
                    "BatchId", "BatchId");

                bulkCopy.ColumnMappings.Add(
                    "Prefix", "Prefix");

                bulkCopy.ColumnMappings.Add(
                    "Perimetre", "Perimetre");

                bulkCopy.ColumnMappings.Add(
                    "Numero", "Numero");

                await bulkCopy.WriteToServerAsync(
                    table,
                    cancellationToken);
            }

            await transaction.CommitAsync(cancellationToken);
        }
        catch
        {
            await transaction.RollbackAsync(
                CancellationToken.None);

            throw;
        }
    }

    private async Task PublierLotAsync(
        int domainId,
        Guid batchId,
        CancellationToken cancellationToken)
    {
        await using var connection =
            new SqlConnection(_connectionString);

        await connection.OpenAsync(cancellationToken);

        await using var command = new SqlCommand(
            "dbo.PublierNouveauStock",
            connection)
        {
            CommandType = CommandType.StoredProcedure,
            CommandTimeout = 120
        };

        command.Parameters.Add("@DomainId", SqlDbType.Int)
            .Value = domainId;

        command.Parameters.Add("@BatchId", SqlDbType.UniqueIdentifier)
            .Value = batchId;

        await command.ExecuteNonQueryAsync(cancellationToken);
    }

    private static DataTable ConstruireDataTable(
        int domainId,
        Guid batchId,
        List<NumeroSource> numeros)
    {
        var table = new DataTable();

        table.Columns.Add("DomainId", typeof(int));
        table.Columns.Add("BatchId", typeof(Guid));
        table.Columns.Add("Prefix", typeof(string));
        table.Columns.Add("Perimetre", typeof(string));
        table.Columns.Add("Numero", typeof(string));

        foreach (var numero in numeros)
        {
            table.Rows.Add(
                domainId,
                batchId,
                numero.Prefix,
                numero.Perimetre,
                numero.Numero);
        }

        return table;
    }

    private static void ValiderNumeros(
        List<NumeroSource> numeros)
    {
        foreach (var n in numeros)
        {
            if (n.Prefix is null ||
                n.Prefix.Length != 1 ||
                !EstAlphanumerique(n.Prefix))
                throw new ArgumentException("Prefix invalide.");

            if (n.Perimetre is null ||
                n.Perimetre.Length != 2 ||
                !EstAlphanumerique(n.Perimetre))
                throw new ArgumentException("Perimetre invalide.");

            if (n.Numero is null ||
                n.Numero.Length != 5 ||
                n.Numero.Any(c => c is < '0' or > '9'))
                throw new ArgumentException("Numero invalide.");
        }

        var doublons = numeros
            .GroupBy(n => new
            {
                n.Prefix,
                n.Perimetre,
                n.Numero
            })
            .Any(g => g.Count() > 1);

        if (doublons)
            throw new ArgumentException(
                "Le snapshot contient des doublons.");
    }

    private static bool EstAlphanumerique(string value)
    {
        return value.All(c =>
            c is >= '0' and <= '9' or >= 'A' and <= 'Z');
    }
}
```

### 5\. Worker d'import quotidien

Le worker récupère le snapshot complet auprès de ta source externe, puis le transmet au repository.

Je laisse volontairement l'accès à la source externe sous forme d'interface, car cela dépend de ton API externe.

### Interface de la source

```csharp
public interface ISourceNumerosClient
{
    Task<IReadOnlyList<NumeroSource>> RecupererSnapshotAsync(
        int domainId,
        CancellationToken cancellationToken);
}
```

### Worker

```csharp

using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

public sealed class SourceImportWorker : BackgroundService
{
    private readonly ISourceNumerosClient _sourceClient;
    private readonly ImportRepository _importRepository;
    private readonly ILogger<SourceImportWorker> _logger;

    public SourceImportWorker(
        ISourceNumerosClient sourceClient,
        ImportRepository importRepository,
        ILogger<SourceImportWorker> logger)
    {
        _sourceClient = sourceClient;
        _importRepository = importRepository;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await ImporterTousLesDomainesAsync(stoppingToken);
            }
            catch (OperationCanceledException)
                when (stoppingToken.IsCancellationRequested)
            {
                break;
            }
            catch (Exception ex)
            {
                _logger.LogError(
                    ex,
                    "Erreur pendant l'import des snapshots.");
            }

            // Import quotidien.
            await Task.Delay(
                TimeSpan.FromHours(24),
                stoppingToken);
        }
    }

    private async Task ImporterTousLesDomainesAsync(
        CancellationToken cancellationToken)
    {
        var domainIds = await RecupererDomainesActifsAsync(
            cancellationToken);

        foreach (var domainId in domainIds)
        {
            cancellationToken.ThrowIfCancellationRequested();

            try
            {
                _logger.LogInformation(
                    "Début import du domaine {DomainId}",
                    domainId);

                var snapshot =
                    await _sourceClient.RecupererSnapshotAsync(
                        domainId,
                        cancellationToken);

                // Important : vérifier ici que la source a bien
                // retourné un snapshot complet et non une page isolée.

                await _importRepository.ChargerEtPublierAsync(
                    domainId,
                    snapshot,
                    cancellationToken);

                _logger.LogInformation(
                    "Import terminé pour le domaine {DomainId}. " +
                    "{Nombre} numéros importés.",
                    domainId,
                    snapshot.Count);
            }
            catch (Exception ex)
                when (ex is not OperationCanceledException)
            {
                _logger.LogError(
                    ex,
                    "Erreur import du domaine {DomainId}",
                    domainId);
            }
        }
    }

    private async Task<List<int>> RecupererDomainesActifsAsync(
        CancellationToken cancellationToken)
    {
        // À remplacer par la lecture de dbo.Domaines
        // via un repository dédié.
        throw new NotImplementedException();
    }
}
```

J'ai laissé `RecupererDomainesActifsAsync` à compléter : il doit lire les domaines actifs dans SQL Server. Il ne faut pas maintenir une liste de domaines en dur dans le worker.

### 6\. Appel depuis le contrôleur API

Voici un exemple d'endpoint de génération.

```csharp

using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/numeros")]
public sealed class NumeroController : ControllerBase
{
    private readonly NumeroRepository _repository;

    public NumeroController(NumeroRepository repository)
    {
        _repository = repository;
    }

    [HttpPost("generer")]
    public async Task<ActionResult<NumeroGenere>> Generer(
        [FromBody] GenerationRequest request,
        CancellationToken cancellationToken)
    {
        try
        {
            var resultat = await _repository.GenererAsync(
                request,
                cancellationToken);

            return Ok(resultat);
        }
        catch (SqlException ex) when (ex.Number == 50017)
        {
            return Conflict(new
            {
                message = "Aucun numéro disponible pour cette combinaison."
            });
        }
        catch (SqlException ex) when (ex.Number == 50010)
        {
            return StatusCode(503, new
            {
                message = "Le générateur est momentanément occupé."
            });
        }
    }
}
```

### 7\. Enregistrement des services dans `Program.cs`

```csharp
builder.Services.AddScoped<NumeroRepository>();
builder.Services.AddScoped<ImportRepository>();

builder.Services.AddScoped<ISourceNumerosClient, SourceNumerosClient>();

builder.Services.AddHostedService<SourceImportWorker>();
```

`SourceNumerosClient` est à implémenter selon le service externe qui fournit tes snapshots.

### 8\. Fonctionnement global

API de génération

* Réception de `DomainId`, `Prefix`, `Perimetre` et `IdempotenceKey`.

* Appel de `dbo.GenererNumero`.

* Verrou SQL par domaine.

* Vérification du lot actif et sélection du numéro disponible.

* Enregistrement et retour du numéro.

Worker d'import

* Récupération du snapshot complet.

* Création du lot.

* Insertion massive avec `SqlBulkCopy`.

* Publication transactionnelle du lot.

* Suppression des anciennes données et des attributions confirmées.

### Trois précautions avant la mise en production

* Worker : un snapshot doit être complètement récupéré et validé avant de remplacer le stock actif. Si la récupération externe échoue, l'ancien lot reste actif.

* Idempotence : le client doit réutiliser exactement la même clé lors d'une nouvelle tentative. Attention, comme décidé, cette garantie ne subsiste que tant que la ligne d'attribution existe.

* Sécurité SQL : l'identité utilisée par les API doit avoir les droits d'exécution sur `GenererNumero`, et celle du worker les droits nécessaires à l'import et à la publication. Évite de donner des droits d'administration SQL aux applications.

Mon conseil : garde cette séparation. Les deux serveurs API exécutent exactement le même code et appellent la même base SQL ; le worker reste indépendant. Cela rend le déploiement sur tes deux serveurs IIS/ARR simple et évite d'avoir à synchroniser de l'état en mémoire entre les instances.
