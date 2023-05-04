# Sections

The API project is the one responsible for loading configuration files and registering all services by calling the infrastructure project. This project got the following:

## Configurations
Inside the `Configurations` folder you will find `.json` files with application configurations. These configuration files have to be registered in the `Startup.cs` in the same folder. The `Startup.cs` file has a public method to configure the `HostBuilder` and is called when the API is booting by calling `AddConfigurations` from `Program.cs`.

```csharp
builder.Host.AddConfigurations(); // <-- This is called from API/Program.cs
```

If you add any new configuration files, you have to add them in the `Configurations/Startup.cs` file in order to use them from `IConfiguration`.

## Controllers
## Mappings
## Properties