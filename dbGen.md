Voici la version consolidée des scripts SQL Server, avec toutes les modifications décidées.

Je pars sur une création complète des tables, et non une migration des anciennes tables.

### Règles retenues

* 40 domaines, avec un verrou SQL par domaine.

* `Prefix` : alphanumérique sur 1 caractère.

* `Perimetre` : alphanumérique sur 2 caractères.

* 100 000 numéros possibles (`00000` à `99999`) pour chaque combinaison domaine / préfixe / périmètre.

* Un même numéro peut être utilisé dans plusieurs combinaisons différentes.

* Un seul lot source actif par domaine.

* À la publication d'un nouveau lot, suppression de l'ancien lot et des attributions confirmées par la source.

* Pas de `SourceVersion`, pas de table `Referentiels`, pas de table `Prefixes` ou `Perimetres`.

* Idempotence stockée dans `NumerosAttribues`.

* Le verrou reste `GenerateurNumeros:<DomainId>`.

### 1\. Création des tables

L'ordre de création tient compte des clés étrangères.

```sql

CREATE TABLE dbo.Domaines
(
    DomainId INT NOT NULL,
    Actif BIT NOT NULL
        CONSTRAINT DF_Domaines_Actif DEFAULT 1,

    CONSTRAINT PK_Domaines
        PRIMARY KEY (DomainId)
);
GO

CREATE TABLE dbo.NumerosPossibles
(
    Numero CHAR(5) NOT NULL,
    ChiffreFinal TINYINT NOT NULL,

    CONSTRAINT PK_NumerosPossibles
        PRIMARY KEY (Numero),

    CONSTRAINT CK_NumerosPossibles_Numero
        CHECK (Numero NOT LIKE '%[^0-9]%'),

    CONSTRAINT CK_NumerosPossibles_ChiffreFinal
        CHECK (ChiffreFinal BETWEEN 0 AND 9)
);
GO

CREATE INDEX IX_NumerosPossibles_ChiffreFinal
ON dbo.NumerosPossibles (ChiffreFinal, Numero);
GO

CREATE TABLE dbo.ImportBatch
(
    DomainId INT NOT NULL,
    BatchId UNIQUEIDENTIFIER NOT NULL,
    NombreAttendu BIGINT NOT NULL,
    DateCreationUtc DATETIME2(3) NOT NULL
        CONSTRAINT DF_ImportBatch_DateCreation
        DEFAULT SYSUTCDATETIME(),
    DatePublicationUtc DATETIME2(3) NULL,

    CONSTRAINT PK_ImportBatch
        PRIMARY KEY (DomainId, BatchId),

    CONSTRAINT FK_ImportBatch_Domaines
        FOREIGN KEY (DomainId)
        REFERENCES dbo.Domaines (DomainId),

    CONSTRAINT CK_ImportBatch_NombreAttendu
        CHECK (NombreAttendu >= 0)
);
GO

CREATE TABLE dbo.NumerosSourceLot
(
    DomainId INT NOT NULL,
    BatchId UNIQUEIDENTIFIER NOT NULL,
    Prefix CHAR(1) NOT NULL,
    Perimetre CHAR(2) NOT NULL,
    Numero CHAR(5) NOT NULL,

    CONSTRAINT PK_NumerosSourceLot
        PRIMARY KEY
        (
            DomainId,
            BatchId,
            Prefix,
            Perimetre,
            Numero
        ),

    CONSTRAINT FK_NumerosSourceLot_Batch
        FOREIGN KEY (DomainId, BatchId)
        REFERENCES dbo.ImportBatch (DomainId, BatchId)
        ON DELETE CASCADE,

    CONSTRAINT FK_NumerosSourceLot_Numero
        FOREIGN KEY (Numero)
        REFERENCES dbo.NumerosPossibles (Numero),

    CONSTRAINT CK_NumerosSourceLot_Prefix
        CHECK (Prefix COLLATE Latin1_General_100_BIN2
               LIKE '[0-9A-Z]'),

    CONSTRAINT CK_NumerosSourceLot_Perimetre
        CHECK (Perimetre COLLATE Latin1_General_100_BIN2
               LIKE '[0-9A-Z][0-9A-Z]')
);
GO

CREATE TABLE dbo.ImportEtat
(
    DomainId INT NOT NULL,
    BatchId UNIQUEIDENTIFIER NULL,
    DatePublicationUtc DATETIME2(3) NULL,

    CONSTRAINT PK_ImportEtat
        PRIMARY KEY (DomainId),

    CONSTRAINT FK_ImportEtat_Domaines
        FOREIGN KEY (DomainId)
        REFERENCES dbo.Domaines (DomainId),

    CONSTRAINT FK_ImportEtat_Batch
        FOREIGN KEY (DomainId, BatchId)
        REFERENCES dbo.ImportBatch (DomainId, BatchId)
);
GO

CREATE TABLE dbo.NumerosAttribues
(
    DomainId INT NOT NULL,
    Prefix CHAR(1) NOT NULL,
    Perimetre CHAR(2) NOT NULL,
    Numero CHAR(5) NOT NULL,

    IdempotenceKey NVARCHAR(100) NOT NULL,
    DateAttributionUtc DATETIME2(3) NOT NULL,

    CONSTRAINT PK_NumerosAttribues
        PRIMARY KEY
        (
            DomainId,
            Prefix,
            Perimetre,
            Numero
        ),

    CONSTRAINT UQ_NumerosAttribues_Idempotence
        UNIQUE
        (
            DomainId,
            Prefix,
            Perimetre,
            IdempotenceKey
        ),

    CONSTRAINT FK_NumerosAttribues_Domaines
        FOREIGN KEY (DomainId)
        REFERENCES dbo.Domaines (DomainId),

    CONSTRAINT FK_NumerosAttribues_Numero
        FOREIGN KEY (Numero)
        REFERENCES dbo.NumerosPossibles (Numero),

    CONSTRAINT CK_NumerosAttribues_Prefix
        CHECK (Prefix COLLATE Latin1_General_100_BIN2
               LIKE '[0-9A-Z]'),

    CONSTRAINT CK_NumerosAttribues_Perimetre
        CHECK (Perimetre COLLATE Latin1_General_100_BIN2
               LIKE '[0-9A-Z][0-9A-Z]')
);
GO

CREATE TABLE dbo.GenerateurEtat
(
    DomainId INT NOT NULL,
    ProchainChiffre TINYINT NOT NULL
        CONSTRAINT DF_GenerateurEtat_ProchainChiffre DEFAULT 0,

    CONSTRAINT PK_GenerateurEtat
        PRIMARY KEY (DomainId),

    CONSTRAINT FK_GenerateurEtat_Domaines
        FOREIGN KEY (DomainId)
        REFERENCES dbo.Domaines (DomainId),

    CONSTRAINT CK_GenerateurEtat_Chiffre
        CHECK (ProchainChiffre BETWEEN 0 AND 9)
);
GO
```

Les clés primaires de `NumerosSourceLot` et `NumerosAttribues` servent aussi les recherches par domaine, préfixe et périmètre. Je conserve donc ces index sans en ajouter d'inutiles pour le moment.

### 2\. Initialisation des 100 000 numéros

À exécuter une seule fois.

```sql

;WITH D AS
(
    SELECT n
    FROM (VALUES
        (0),(1),(2),(3),(4),
        (5),(6),(7),(8),(9)
    ) V(n)
),
N AS
(
    SELECT
        A.n
        + B.n * 10
        + C.n * 100
        + D.n * 1000
        + E.n * 10000 AS Valeur
    FROM D A
    CROSS JOIN D B
    CROSS JOIN D C
    CROSS JOIN D D
    CROSS JOIN D E
)
INSERT INTO dbo.NumerosPossibles
(
    Numero,
    ChiffreFinal
)
SELECT
    RIGHT('00000' + CONVERT(VARCHAR(5), Valeur), 5),
    Valeur % 10
FROM N;
GO
```

### 3\. Procédure d'initialisation d'un domaine

À appeler lors de la création d'un domaine.

```sql

CREATE OR ALTER PROCEDURE dbo.InitialiserDomaine
    @DomainId INT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    BEGIN TRY
        BEGIN TRANSACTION;

        IF NOT EXISTS
        (
            SELECT 1
            FROM dbo.Domaines
            WHERE DomainId = @DomainId
        )
            THROW 50001, 'Domaine inexistant.', 1;

        IF NOT EXISTS
        (
            SELECT 1
            FROM dbo.GenerateurEtat
            WHERE DomainId = @DomainId
        )
        BEGIN
            INSERT INTO dbo.GenerateurEtat
            (
                DomainId,
                ProchainChiffre
            )
            VALUES
            (
                @DomainId,
                0
            );
        END;

        IF NOT EXISTS
        (
            SELECT 1
            FROM dbo.ImportEtat
            WHERE DomainId = @DomainId
        )
        BEGIN
            INSERT INTO dbo.ImportEtat
            (
                DomainId,
                BatchId,
                DatePublicationUtc
            )
            VALUES
            (
                @DomainId,
                NULL,
                NULL
            );
        END;

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH;
END;
GO
```

### 4\. Création d'un lot d'import

Le worker appelle cette procédure avant de charger le snapshot complet.

```sql

CREATE OR ALTER PROCEDURE dbo.CreerImportBatch
    @DomainId INT,
    @BatchId UNIQUEIDENTIFIER,
    @NombreAttendu BIGINT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    IF @NombreAttendu < 0
        THROW 50002, 'Nombre attendu invalide.', 1;

    IF NOT EXISTS
    (
        SELECT 1
        FROM dbo.Domaines
        WHERE DomainId = @DomainId
          AND Actif = 1
    )
        THROW 50003, 'Domaine inexistant ou inactif.', 1;

    INSERT INTO dbo.ImportBatch
    (
        DomainId,
        BatchId,
        NombreAttendu
    )
    VALUES
    (
        @DomainId,
        @BatchId,
        @NombreAttendu
    );
END;
GO
```

Le worker charge ensuite les lignes de `NumerosSourceLot`, idéalement avec `SqlBulkCopy`.

### 5\. Publication du nouveau lot

C'est la procédure appelée lorsque le snapshot est intégralement chargé.

Elle :

* prend le verrou du domaine ;

* vérifie le nombre de lignes importées ;

* active le nouveau lot ;

* supprime les attributions confirmées par la source ;

* supprime les anciens lots ;

* valide l'ensemble dans une seule transaction.

```sql

CREATE OR ALTER PROCEDURE dbo.PublierNouveauStock
    @DomainId INT,
    @BatchId UNIQUEIDENTIFIER
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    DECLARE @Resource NVARCHAR(255);
    DECLARE @LockResult INT;
    DECLARE @NombreAttendu BIGINT;
    DECLARE @NombreImporte BIGINT;

    SET @Resource =
        CONCAT(N'GenerateurNumeros:', @DomainId);

    BEGIN TRY
        BEGIN TRANSACTION;

        EXEC @LockResult = sys.sp_getapplock
            @Resource = @Resource,
            @LockMode = 'Exclusive',
            @LockOwner = 'Transaction',
            @LockTimeout = 10000,
            @DbPrincipal = 'public';

        IF @LockResult < 0
            THROW 50004, 'Impossible de verrouiller le domaine.', 1;

        SELECT
            @NombreAttendu = NombreAttendu
        FROM dbo.ImportBatch
        WHERE DomainId = @DomainId
          AND BatchId = @BatchId
          AND DatePublicationUtc IS NULL;

        IF @NombreAttendu IS NULL
            THROW 50005, 'Lot inexistant ou deja publie.', 1;

        SELECT
            @NombreImporte = COUNT_BIG(*)
        FROM dbo.NumerosSourceLot
        WHERE DomainId = @DomainId
          AND BatchId = @BatchId;

        IF @NombreImporte <> @NombreAttendu
            THROW 50006, 'Le nombre de numeros importes est incorrect.', 1;

        IF NOT EXISTS
        (
            SELECT 1
            FROM dbo.ImportEtat
            WHERE DomainId = @DomainId
        )
            THROW 50007, 'Etat du domaine non initialise.', 1;

        -- Marquer le nouveau lot comme publie.
        UPDATE dbo.ImportBatch
        SET DatePublicationUtc = SYSUTCDATETIME()
        WHERE DomainId = @DomainId
          AND BatchId = @BatchId;

        -- Basculer le pointeur vers le nouveau lot.
        UPDATE dbo.ImportEtat
        SET
            BatchId = @BatchId,
            DatePublicationUtc = SYSUTCDATETIME()
        WHERE DomainId = @DomainId;

        -- Supprimer les attributions désormais confirmées
        -- par la source, pour le même domaine, préfixe,
        -- périmètre et numéro.
        DELETE a
        FROM dbo.NumerosAttribues a
        INNER JOIN dbo.NumerosSourceLot s
            ON s.DomainId = a.DomainId
           AND s.BatchId = @BatchId
           AND s.Prefix = a.Prefix
           AND s.Perimetre = a.Perimetre
           AND s.Numero = a.Numero
        WHERE a.DomainId = @DomainId;

        -- Supprimer tous les anciens lots.
        -- Les lignes NumerosSourceLot sont supprimées
        -- automatiquement grâce au ON DELETE CASCADE.
        DELETE FROM dbo.ImportBatch
        WHERE DomainId = @DomainId
          AND BatchId <> @BatchId;

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH;
END;
GO
```

Important : cette suppression des anciens lots suppose bien qu'un seul chargement par domaine soit en cours à la fois. C'est cohérent avec ton worker unique. Il faut aussi que le worker ne commence pas à charger un lot avant d'avoir terminé le précédent.

### 6\. Procédure de génération d'un numéro

C'est la procédure principale appelée par l'API.

Le verrou est pris au niveau du domaine, mais la recherche, l'idempotence et l'unicité sont gérées par combinaison domaine / préfixe / périmètre.

```sql

CREATE OR ALTER PROCEDURE dbo.GenererNumero
    @DomainId INT,
    @Prefix CHAR(1),
    @Perimetre CHAR(2),
    @IdempotenceKey NVARCHAR(100)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    DECLARE @Resource NVARCHAR(255);
    DECLARE @LockResult INT;

    DECLARE @BatchIdActif UNIQUEIDENTIFIER;
    DECLARE @Numero CHAR(5);
    DECLARE @ChiffreFinal TINYINT;
    DECLARE @StartDigit TINYINT;
    DECLARE @Offset INT = 0;

    SET @Resource =
        CONCAT(N'GenerateurNumeros:', @DomainId);

    BEGIN TRY
        BEGIN TRANSACTION;

        -- Verrou exclusif au niveau du domaine.
        EXEC @LockResult = sys.sp_getapplock
            @Resource = @Resource,
            @LockMode = 'Exclusive',
            @LockOwner = 'Transaction',
            @LockTimeout = 10000,
            @DbPrincipal = 'public';

        IF @LockResult < 0
            THROW 50010, 'Impossible de verrouiller le domaine.', 1;

        -- Vérification du domaine.
        IF NOT EXISTS
        (
            SELECT 1
            FROM dbo.Domaines
            WHERE DomainId = @DomainId
              AND Actif = 1
        )
            THROW 50011, 'Domaine inexistant ou inactif.', 1;

        -- Vérification du préfixe et du périmètre.
        IF @Prefix IS NULL
           OR @Prefix COLLATE Latin1_General_100_BIN2
              NOT LIKE '[0-9A-Z]'
            THROW 50012, 'Prefix invalide.', 1;

        IF @Perimetre IS NULL
           OR @Perimetre COLLATE Latin1_General_100_BIN2
              NOT LIKE '[0-9A-Z][0-9A-Z]'
            THROW 50013, 'Perimetre invalide.', 1;

        IF @IdempotenceKey IS NULL
           OR LEN(@IdempotenceKey) = 0
            THROW 50014, 'Cle idempotence invalide.', 1;

        -- Vérifier si cette demande a déjà été traitée.
        SELECT
            @Numero = Numero
        FROM dbo.NumerosAttribues
        WHERE DomainId = @DomainId
          AND Prefix = @Prefix
          AND Perimetre = @Perimetre
          AND IdempotenceKey = @IdempotenceKey;

        IF @Numero IS NOT NULL
        BEGIN
            COMMIT TRANSACTION;

            SELECT
                @DomainId AS DomainId,
                @Prefix AS Prefix,
                @Perimetre AS Perimetre,
                @Numero AS Numero;

            RETURN;
        END;

        -- Récupérer le lot actif du domaine.
        SELECT
            @BatchIdActif = ie.BatchId
        FROM dbo.ImportEtat ie
        INNER JOIN dbo.ImportBatch ib
            ON ib.DomainId = ie.DomainId
           AND ib.BatchId = ie.BatchId
        WHERE ie.DomainId = @DomainId
          AND ib.DatePublicationUtc IS NOT NULL;

        IF @BatchIdActif IS NULL
            THROW 50015, 'Aucun lot source actif pour ce domaine.', 1;

        -- Récupérer le prochain chiffre final.
        SELECT
            @StartDigit = ProchainChiffre
        FROM dbo.GenerateurEtat
        WHERE DomainId = @DomainId;

        IF @StartDigit IS NULL
            THROW 50016, 'Generateur non initialise.', 1;

        -- Essayer les 10 chiffres finaux dans l'ordre cyclique.
        WHILE @Offset < 10 AND @Numero IS NULL
        BEGIN
            SET @ChiffreFinal =
                (@StartDigit + @Offset) % 10;

            SELECT TOP (1)
                @Numero = p.Numero
            FROM dbo.NumerosPossibles p
            WHERE p.ChiffreFinal = @ChiffreFinal

              -- Exclure les numéros présents dans le snapshot actif
              -- pour ce domaine, ce préfixe et ce périmètre.
              AND NOT EXISTS
              (
                  SELECT 1
                  FROM dbo.NumerosSourceLot s
                  WHERE s.DomainId = @DomainId
                    AND s.BatchId = @BatchIdActif
                    AND s.Prefix = @Prefix
                    AND s.Perimetre = @Perimetre
                    AND s.Numero = p.Numero
              )

              -- Exclure les numéros déjà attribués
              -- dans cette même combinaison.
              AND NOT EXISTS
              (
                  SELECT 1
                  FROM dbo.NumerosAttribues a
                  WHERE a.DomainId = @DomainId
                    AND a.Prefix = @Prefix
                    AND a.Perimetre = @Perimetre
                    AND a.Numero = p.Numero
              )

            ORDER BY NEWID();

            SET @Offset = @Offset + 1;
        END;

        IF @Numero IS NULL
            THROW 50017, 'Aucun numero disponible pour cette combinaison.', 1;

        -- Enregistrer l'attribution.
        INSERT INTO dbo.NumerosAttribues
        (
            DomainId,
            Prefix,
            Perimetre,
            Numero,
            IdempotenceKey,
            DateAttributionUtc
        )
        VALUES
        (
            @DomainId,
            @Prefix,
            @Perimetre,
            @Numero,
            @IdempotenceKey,
            SYSUTCDATETIME()
        );

        -- Préparer le chiffre final suivant.
        UPDATE dbo.GenerateurEtat
        SET ProchainChiffre = (@ChiffreFinal + 1) % 10
        WHERE DomainId = @DomainId;

        COMMIT TRANSACTION;

        SELECT
            @DomainId AS DomainId,
            @Prefix AS Prefix,
            @Perimetre AS Perimetre,
            @Numero AS Numero;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH;
END;
GO
```

### 7\. Exemple d'utilisation

Initialisation d'un domaine :

```sql
INSERT INTO dbo.Domaines (DomainId, Actif)
VALUES (1, 1);

EXEC dbo.InitialiserDomaine
    @DomainId = 1;
```

Création d'un lot :

```sql
DECLARE @BatchId UNIQUEIDENTIFIER = NEWID();

EXEC dbo.CreerImportBatch
    @DomainId = 1,
    @BatchId = @BatchId,
    @NombreAttendu = 30000;

-- Le worker charge ensuite les lignes de NumerosSourceLot
-- pour ce DomainId et ce BatchId.

EXEC dbo.PublierNouveauStock
    @DomainId = 1,
    @BatchId = @BatchId;
```

Génération d'un numéro :

```sql
EXEC dbo.GenererNumero
    @DomainId = 1,
    @Prefix = 'A',
    @Perimetre = '01',
    @IdempotenceKey = 'REQ-2026-000001';
```

La réponse contient le domaine, le préfixe, le périmètre et le numéro généré.

### 8\. Index complémentaires et vérifications

Les clés primaires couvrent déjà les principales recherches. Je recommande néanmoins un index pour retrouver rapidement les attributions d'un domaine et d'un contexte, notamment lors des contrôles et opérations de maintenance :

```sql
CREATE INDEX IX_NumerosAttribues_DomaineContexte
ON dbo.NumerosAttribues
(
    DomainId,
    Prefix,
    Perimetre
)
INCLUDE (Numero, IdempotenceKey);
GO
```

Cet index est facultatif au départ : la clé primaire commence déjà par ces trois colonnes. Il peut donc être inutile et augmenter le coût des écritures. Je commencerais sans lui.

### Points importants à respecter

* Import du snapshot : le `NombreAttendu` doit correspondre au nombre de lignes distinctes attendues dans le lot, puisque la clé primaire interdit les doublons.

* Publication : le worker doit avoir fini le chargement avant d'appeler `PublierNouveauStock`.

* Verrouillage : toutes les opérations qui modifient les attributions ou publient un lot doivent prendre le même verrou par domaine.

* Idempotence : comme convenu, la clé est supprimée avec l'attribution lorsque la source confirme le numéro. Une nouvelle tentative après cette suppression pourra donc générer un autre numéro. C'est la conséquence du choix de ne pas conserver d'historique d'idempotence séparé.

* Capacité : chaque combinaison dispose de 100 000 valeurs, de `00000` à `99999` inclus. Le numéro `100000` n'est pas inclus, car il nécessiterait six caractères.

Dernière recommandation : avant mise en production, je testerais particulièrement la publication d'un lot pendant des générations simultanées sur le même domaine. Le verrou transactionnel garantit que les générations voient soit l'ancien lot, soit le nouveau, jamais un état intermédiaire.
