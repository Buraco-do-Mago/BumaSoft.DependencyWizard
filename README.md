# BumaSoft.DependencyWizard

> An ancient mage specialized in the craft of injecting your nasty services and configurations.

DependencyWizard is an attribute-based registration library for `Microsoft.Extensions.DependencyInjection`. Instead of maintaining a long list of `services.AddScoped<...>()` and `services.Configure<...>()` calls, you mark your classes with an attribute and let the wizard scan your assemblies and register everything for you. It covers services, strongly typed configuration classes (options pattern), and, through a companion package, Semantic Kernel plugins.

## Features

- **`[Service]` attribute**: registers a class as transient, scoped or singleton, either as its concrete type, as an abstraction, or both.
- **`[Configuration]` attribute**: binds a class to a configuration section and makes it injectable directly, with values refreshed per scope when the configuration reloads.
- **`[Plugin]` attribute** (`BumaSoft.DependencyWizard.SemanticKernel`): adds a class to a Semantic Kernel as a plugin and registers it in the service container with the lifetime you choose.
- **Validation up front**: invalid `[Service]` setups are collected and reported together in a single `InvalidOperationException` at registration time.

## Installation

Both packages are published on NuGet and target **.NET 10**.

```bash
dotnet add package BumaSoft.DependencyWizard

# Optional: Semantic Kernel plugin support
dotnet add package BumaSoft.DependencyWizard.SemanticKernel
```

## Usage

### Services

```csharp
using BumaSoft.DependencyWizard.Services;

// Registered as its concrete type (default mode), scoped (default lifetime).
[Service]
public class SpellBook;

// Registered only as IPotionBrewer.
[Service(ServiceScope.Singleton, injectionType: typeof(IPotionBrewer), injectionMode: InjectionMode.Abstraction)]
public class PotionBrewer : IPotionBrewer;

// Registered as both Familiar and IFamiliar, resolving to the same instance.
[Service(ServiceScope.Scoped, injectionType: typeof(IFamiliar), injectionMode: InjectionMode.Both)]
public class Familiar : IFamiliar;
```

```csharp
services.InjectServices([typeof(SpellBook).Assembly]);
```

| `InjectionMode` | Registers | Requires `injectionType` |
| --- | --- | --- |
| `Concrete` (default) | the class itself | no (must be omitted) |
| `Abstraction` | `injectionType` → class | yes |
| `Both` | the class, plus `injectionType` pointing to the same instance | yes |

`ServiceScope` can be `Transient`, `Scoped` (default) or `Singleton`.

### Configurations

```csharp
using BumaSoft.DependencyWizard.Configurations;

// Bound to the "Tower" section.
[Configuration(Section = "Tower")]
public class TowerSettings
{
    public string? Name { get; set; }
}

// Without a section, the class name is used ("ManaSettings").
[Configuration]
public class ManaSettings
{
    public int MaxMana { get; set; }
}
```

```csharp
services.InjectConfigurations(configuration, [typeof(TowerSettings).Assembly]);
```

Each class is registered with `services.Configure<T>()` and also as a scoped `T` (read from `IOptionsSnapshot<T>`), so it can be injected directly:

```csharp
public class Gatekeeper(TowerSettings tower) { /* ... */ }
```

The section is required: resolving a configuration class whose section is missing throws an `InvalidOperationException`.

### Semantic Kernel plugins

```csharp
using BumaSoft.DependencyWizard.SemanticKernel.Plugins;
using BumaSoft.DependencyWizard.Services;
using Microsoft.SemanticKernel;

[Plugin(ServiceScope.Singleton)] // Scoped by default
public class OraclePlugin
{
    [KernelFunction("tell-fortune")]
    public string TellFortune() => "You will write fewer registrations.";
}
```

```csharp
services.AddKernel().InjectPlugins(services, [typeof(OraclePlugin).Assembly]);
```

## License

Distributed under the [MIT License](LICENSE).
