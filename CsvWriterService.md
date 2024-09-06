The CsvWriterService offers the possibility to pass any list model in order to generate a CSV file from it.

# Usage

## Instance
```csharp
private void DeineMethode()
{
   var model = new SomeModel();
   var logger = new ILogger<CsvWriterService>();
   var service = new CsvWriterService(logger);
   await service,Write(model, pathWithFilename);
}
```

## Instanzierung via DependencyInjection (Program.cs)
```csharp
Host.CreateDefaultBuilder(args)
    .ConfigureAppConfiguration((hostingContext, configuration) =>
    {
        configuration.Sources.Clear();
        configuration.AddJsonFile("appsettings.json", optional: true, reloadOnChange: true);
        IConfigurationRoot configurationRoot = configuration.Build();
        Configuration = configurationRoot;              
	}).ConfigureServices((services) =>
    {
        services.AddSingleton<IConfigurationRoot>(Configuration);
        services.AddHostedService<ConsoleService>(); // This is the main service, who holds all methods we are using.
        services.AddSingleton<ICsvWriterService, CsvWriterService>();
    });
```

## Usage after Dependency Injection
```csharp
private void DeineMethode()
{
   var model = new SomeModel();
   await _service,Write(model, pathWithFilename);
}

```

