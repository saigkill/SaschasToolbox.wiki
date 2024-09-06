The CsvWriterService offers the possibility of passing any list model in order to generate a CSV file from it.

# Usage

## Instantiation in a class

```csharp
private void YourMethod()
{
var model = new SomeModel();
var logger = new ILogger<CsvWriterService>();
var service = new CsvWriterService(logger);
await service,Write(model, pathWithFilename);
} ``` 

## Instantiation via DependencyInjection (Program.cs) 

```csharp Host.CreateDefaultBuilder(args) .ConfigureAppConfiguration((hostingContext, configuration) => { configuration.Sources.Clear(); configuration.AddJsonFile("appsettings.json", optional: true, reloadOnChange: true); IConfigurationRoot configurationRoot = configuration.Build(); = configurationRoot; }).ConfigureServices((services) => { services.AddSingleton<IConfigurationRoot>(Configuration); services.AddHostedService<ConsoleService>(); // This is the main service, which holds all methods we are using. services.AddSingleton<ICsvWriterService, CsvWriterService>(); });
```

## Application after dependency injection

```csharp
private void YourMethod()
{
var model = new SomeModel();
await _service,Write(model, pathWithFilename);
}

```