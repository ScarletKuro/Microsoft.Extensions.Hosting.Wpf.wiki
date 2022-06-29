You can resolve ViewModels directly from your View xaml.

### Create `IViewModelLocator` interface
List below all your ViewModels.
```CSharp
public interface IViewModelLocator
{
    MainViewModel Main { get; }

    ChildViewModel Child { get; }
}
```

### `IViewModelLocator` implementation
This example is using using `IServiceProvider` from `Microsoft.DependencyInjection`. But you can also use other dependency injections.

```CSharp
public class ViewModelLocator : IViewModelLocator
{
    public IServiceProvider Container { get; }

    public MainViewModel Main => Container.GetRequiredService<MainViewModel>();

    public ChildViewModel Child => Container.GetRequiredService<ChildViewModel>();

    public ViewModelLocator(IServiceProvider container)
    {
        Container = container;
    }
}
```

### Create `ViewModelLocatorHost`
This class will be used to resolve our ViewModels from View xaml.
```CSharp
public class ViewModelLocatorHost : AbstractViewModelLocatorHost<IViewModelLocator>
{
}
```

### Locator resource in `App.xaml`
```XML
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <!--Resources that you need, for example MahApps-->
        </ResourceDictionary.MergedDictionaries>
        <!--Our ViewModelLocatorHost with Locator key name-->
        <locator:ViewModelLocatorHost x:Key="Locator"/>
    </ResourceDictionary>
</Application.Resources>
```

### `IViewModelLocatorInitialization<IViewModelLocator>` in the `App.xaml`

```CSharp
public partial class App : Application, IViewModelLocatorInitialization<IViewModelLocator>, IApplicationInitializeComponent
{
    public void Initialize()
    {
        //Here we can initialize important things. This method always runs on UI thread. 
        //In this example it's empty as we do not have anything to initialize like ReactiveUI
    }
	
    public void InitializeLocator(IViewModelLocator viewModelLocator)
    {
        //Runs after Initialize method.
        //We need to set it so that our <locator:ViewModelLocatorHost x:Key="Locator"/> could resolve ViewModels for DataContext
        //You can also use it as service locator pattern, but I personally recommend you to use it only inside View xaml to bind the DataContext
        var viewModelLocatorHost = ViewModelLocatorHost.GetInstance(this);
        viewModelLocatorHost?.SetViewModelLocator(viewModelLocator);
    }
}
```
⚠️**NB!** `ViewModelLocatorHost.GetInstance(this)` will automatically find the locator even if you rename it(x:Key) in App.xaml, but for better perfomance, startup time, memory usage(it will iterate through Application Dictionary) my personal recommendation is to use `ViewModelLocatorHost.GetInstance(this, "Locator")` instead.

### Additional changes to `Program.cs`
We need to register our ViewModels in the DependencyInjection and also use `UseWpfViewModelLocator` extension method.
```CSharp
public class Program
{
	/// <summary>
	/// The main entry point for the application.
	/// </summary>
	public static void Main(string[] args)
	{
		using IHost host = CreateHostBuilder(args)
			.Build()
			.UseWpfViewModelLocator<App, IViewModelLocator>(provider => new ViewModelLocator(provider)); //<-- new line
		host.Run();
	}

	private static IHostBuilder CreateHostBuilder(string[] args)
	{
		return Host.CreateDefaultBuilder(args)
			.ConfigureServices(ConfigureServices);
	}

	private static void ConfigureServices(HostBuilderContext hostContext, IServiceCollection services)
	{
		services.AddLogging();
		services.AddWpf<App>();

		//Add our view models
		services.AddTransient<MainViewModel>(); //<-- new line
		services.AddTransient<ChildViewModel>(); //<-- new line
	}
}
```

### Resolving ViewModels from View's DataContext xaml
```XML
DataContext="{Binding ViewModelLocator.Main, Mode=OneTime, Source={StaticResource Locator}}"
```