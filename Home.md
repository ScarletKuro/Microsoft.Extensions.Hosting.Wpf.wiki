Welcome to the **Microsoft.Extensions.Hosting.Wpf** wiki!

An unofficial implementation of `Microsoft.Extensions.Hosting` for WPF applications. This library brings the power of the .NET Generic Host to WPF, enabling dependency injection, configuration, logging, and hosted services in your desktop applications.

> This wiki describes **version 5**. Upgrading from 4.x? See [Migrating from 4.x](https://github.com/ScarletKuro/Microsoft.Extensions.Hosting.Wpf/blob/main/CHANGELOG.md#migrating-from-4x) in the changelog.

## Key Features

- **Generic Host integration** for WPF applications, with `Host.CreateApplicationBuilder` (`IHostApplicationBuilder`) or `Host.CreateDefaultBuilder` (`IHostBuilder`)
- **ViewModel Locator pattern** for binding DataContext directly in XAML via DI
- **Constructor injection** in your `App` class
- **Predictable lifecycle**: WPF starts after every hosted service has started and stops before them, and startup failures surface from `host.Run()`
- **System tray icon** support (optional extension)
- **Thread switching** between UI and background threads (optional extension)
- **3rd-party DI container** support (SimpleInjector, Autofac, etc.)
- **Multi-target framework** support: .NET Framework 4.6.2/4.8, .NET 6, 7, 8, 9 and 10

## Table of Contents

1. [Introduction](1.-Introduction-📖)
2. [NuGet Packages](2.-NuGet-packages-📦)
3. [Getting Started](3.-Getting-started-🚀)
4. [ViewModelLocator Feature](4.-ViewModelLocator-feature-💉)
5. [Constructor Injection in App](5.-Constructor-injection-in-App-🔧)
6. [WPF Lifetime](6.-WPF-Lifetime-⏱️)
7. [Threading Extension](7.-Threading-extension-🧵)
8. [TrayIcon Extension](8.-TrayIcon-extension-🔔)
9. [Bootstrap Extension (3rd-party DI)](9.-Bootstrap-extension-🏗️)
10. [Architecture & How It Works](10.-Architecture-&-How-it-works-📐)
11. [API Reference](11.-API-Reference-📚)
12. [Samples Overview](12.-Samples-overview-🧪)
13. [FAQ & Troubleshooting](13.-FAQ-&-Troubleshooting-❓)

## Quick Links

- [GitHub Repository](https://github.com/ScarletKuro/Microsoft.Extensions.Hosting.Wpf)
- [NuGet Package](https://www.nuget.org/packages/Extensions.Hosting.Wpf/)
- [Changelog](https://github.com/ScarletKuro/Microsoft.Extensions.Hosting.Wpf/blob/main/CHANGELOG.md)
- [Samples](https://github.com/ScarletKuro/Microsoft.Extensions.Hosting.Wpf/tree/main/samples)
