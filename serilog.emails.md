Réfléchi pendant 15s

Voici une architecture qui sépare clairement les responsabilités :

* File : configuré entièrement dans `appsettings.json`, avec écriture asynchrone.

* Email : paramètres SMTP et options dans `appsettings.json`, mais création dynamique du sink dans une fonction externe à `Program.cs`.

* Filtrage : seuls les logs avec `Alert = true` déclenchent un email.

* Program.cs : reste léger et ne contient que l'initialisation de Serilog.

### 1\. Packages NuGet

```bash
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Settings.Configuration
dotnet add package Serilog.Sinks.Async
dotnet add package Serilog.Sinks.File
dotnet add package Serilog.Sinks.Email
dotnet add package Serilog.Expressions
```

### 2\. appsettings.json

Le fichier et la console sont configurés directement en JSON. Le sink Email est volontairement absent de `WriteTo`, car il sera ajouté dynamiquement en C#.

```json

{
  "Serilog": {
    "Using": [
      "Serilog.Sinks.Console",
      "Serilog.Sinks.File",
      "Serilog.Sinks.Async"
    ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console"
      },
      {
        "Name": "Async",
        "Args": {
          "configure": [
            {
              "Name": "File",
              "Args": {
                "path": "Logs/application-.log",
                "rollingInterval": "Day",
                "retainedFileCountLimit": 30,
                "fileSizeLimitBytes": 10485760,
                "rollOnFileSizeLimit": true,
                "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff} [{Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}"
              }
            }
          ]
        }
      }
    ]
  },
  "EmailOptions": {
    "Enabled": true,
    "From": "application@domain.com",
    "To": [
      "admin@domain.com",
      "support@domain.com"
    ],
    "Host": "smtp.domain.com",
    "Port": 587,
    "Username": "application@domain.com",
    "Password": "SMTP_PASSWORD",
    "Subject": "[ALERTE APPLICATION]",
    "BatchSizeLimit": 1,
    "BufferingTimeSeconds": 2
  }
}
```

La configuration `Async` imbriquée dans `WriteTo` est bien supportée par Serilog.Settings.Configuration. Elle déporte l'écriture du fichier sur un thread de fond. GitHub +2

### 3\. Classe EmailOptions.cs

On crée une classe dédiée au binding de la section `EmailOptions`.

```csharp

public sealed class EmailOptions
{
    public bool Enabled { get; set; }

    public string From { get; set; } = string.Empty;

    public List<string> To { get; set; } = [];

    public string Host { get; set; } = string.Empty;

    public int Port { get; set; } = 587;

    public string Username { get; set; } = string.Empty;

    public string Password { get; set; } = string.Empty;

    public string Subject { get; set; } = "[ALERTE APPLICATION]";

    public int BatchSizeLimit { get; set; } = 1;

    public int BufferingTimeSeconds { get; set; } = 2;
}
```

### 4\. Fonction externe : EmailLoggerConfiguration.cs

C'est ici que l'on construit dynamiquement la brique Email.

Le filtre est appliqué uniquement à ce sink : les événements non alertes continuent d'être écrits dans le fichier.

```csharp
using System.Net;
using MailKit.Security;
using Serilog;
using Serilog.Events;
using Serilog.Filters;
using Serilog.Formatting.Display;
using Serilog.Sinks.Email;
using Serilog.Sinks.PeriodicBatching;

public static class EmailLoggerConfiguration
{
    public static LoggerConfiguration AddEmailAlerts(
        this LoggerConfiguration loggerConfiguration,
        IConfiguration configuration)
    {
        var options = configuration
            .GetSection("EmailOptions")
            .Get<EmailOptions>();

        if (options is null || !options.Enabled)
            return loggerConfiguration;

        var emailSinkOptions = new EmailSinkOptions
        {
            From = options.From,
            To = options.To,
            Host = options.Host,
            Port = options.Port,

            ConnectionSecurity = SecureSocketOptions.StartTls,

            Credentials = new NetworkCredential(
                options.Username,
                options.Password),

            Subject = new MessageTemplateTextFormatter(
                options.Subject),

            Body = new MessageTemplateTextFormatter(
                "{Timestamp:yyyy-MM-dd HH:mm:ss} [{Level}] {Message:lj}{NewLine}{Exception}"),

            IsBodyHtml = false
        };

        loggerConfiguration.WriteTo.Logger(emailLogger =>
        {
            emailLogger
                .Filter.ByIncludingOnly(logEvent =>
                    logEvent.Properties.TryGetValue(
                        "Alert", out var alert)
                    && alert is ScalarValue { Value: true })

                .WriteTo.Email(
                    options: emailSinkOptions,
                    batchingOptions: new BatchingOptions
                    {
                        BatchSizeLimit = options.BatchSizeLimit,
                        BufferingTimeLimit = TimeSpan.FromSeconds(
                            options.BufferingTimeSeconds),
                        EagerlyEmitFirstEvent = true
                    });
        });

        return loggerConfiguration;
    }
}
```

Les options `EmailSinkOptions` et `BatchingOptions` permettent de configurer le transport SMTP et le traitement en arrière-plan des événements. GitHub +1

### 5\. Program.cs

Il reste maintenant très simple :

```csharp
using Serilog;

var builder = WebApplication.CreateBuilder(args);

builder.Host.UseSerilog((context, services, loggerConfiguration) =>
{
    loggerConfiguration
        .ReadFrom.Configuration(context.Configuration)
        .AddEmailAlerts(context.Configuration);
});

var app = builder.Build();

app.MapGet("/", () => "Application OK");

await app.RunAsync();
```

La fonction `AddEmailAlerts()` est indépendante de `Program.cs` et pourra être réutilisée dans d'autres applications.

### 6\. Utilisation dans les services

Pour déclencher une alerte :

```csharp
_logger
    .ForContext("Alert", true)
    .Error(
        exception,
        "Erreur critique lors du traitement de la commande {OrderId}",
        orderId);
```

Pour un log classique :

```csharp
_logger.Error(
    exception,
    "Erreur technique lors du traitement de la commande {OrderId}",
    orderId);
```

Tu peux aussi créer une extension pour simplifier l'écriture :

```csharp
public static class LoggerExtensions
{
    public static void Alert(
        this ILogger logger,
        Exception exception,
        string messageTemplate,
        params object[] propertyValues)
    {
        logger
            .ForContext("Alert", true)
            .Error(exception, messageTemplate, propertyValues);
    }
}
```

Utilisation :

```csharp
_logger.Alert(
    ex,
    "Erreur critique commande {OrderId}",
    orderId);
```

### 7\. Architecture finale

ILogger / Serilog

File Sink

Async

Configuration JSON

Tous les logs

Email Sink

Batching async

Configuration C# + JSON

Alert = true uniquement

### 8\. Quelques remarques importantes

| Élément                  | Comportement                            |
| ------------------------ | --------------------------------------- |
| File                     | Écriture déportée sur un thread de fond |
| Email                    | Envoi en arrière-plan avec batching     |
| BatchSizeLimit = 1       | Un événement déclenche un envoi         |
| BufferingTimeSeconds = 2 | Délai de traitement                     |
| Alert = true             | Email autorisé                          |
| Alert absent             | Pas d'email                             |

Attention : les deux files d'attente sont en mémoire. En cas d'arrêt brutal, certains logs peuvent être perdus. L'async file sink peut également abandonner des événements si sa file est saturée. Prévois une stratégie de supervision et un arrêt propre de l'application.

Une dernière recommandation : conserve le mot de passe SMTP dans les User Secrets en développement et dans un gestionnaire de secrets en production.

Documentation :

* [Serilog.Sinks.Async](https://github.com/serilog/serilog-sinks-async/blob/dev/README.md?utm_source=chatgpt.com)

* [Serilog.Sinks.Email](https://github.com/serilog/serilog-sinks-email?utm_source=chatgpt.com)

* [Serilog.Settings.Configuration](https://github.1485827954.workers.dev/serilog/serilog-settings-configuration/blob/dev/README.md?utm_source=chatgpt.com)
