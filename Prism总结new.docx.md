Prism Key Concepts
•	Modules
•	Module catalog 
•	Shell
•	Views
•	View Models
•	Models
•	Commands
•	Regions
•	Navigation
•	EventAggregator
•	Dependency Injection (DI) Container
•	Services
•	Controllers
•	Bootstrapper
 
Initializing Applications 
Prism引导程序（bootstrapping）的过程包括创建和配置一个模块目录，创建一个依赖注入容器比如Unity，配置默认的Region Adapter用于UI组合，创建和初始化外壳视图，以及初始化模块。
What Is a Bootstrapper?
Bootstrapper是一个类，负责Prism程序的初始化。
 Basic stages of the bootstrapping process 

Dependency Injection
使用Prism库建立的程序依赖于一个容器提供的依赖注入。

 
Creating the Shell
在Prism程序中，创建主窗体的工作由Bootstrapper负责。这是因为外壳依赖于服务，比如RegionManager，他们需要在窗体显示之前被注册。

 
Start a Prism application 
1.	创建一个Bootstrapper类（继承自UnityBootstrapper或者MefBootstrapper）。

2.	实现CreateShell方法
可以通过Container来Resolve一个你自己的Shell的实例，或者通过ServiceLocator来获得实例。ServiceLocator其实也是通过调用容器来实现它的功能，这样可以做到隐藏容器的目的（容器不可知）。通常应该在代码中明确使用容器而避免使用ServiceLocator。
A.	return this.Container.Resolve<Shell>();

B.	return ServiceLocator.Current.GetInstance<Shell>();

3.	实现InitializeShell方法
初始化并确保显示你的主窗体Shell（设置Shell为Application.Current.MainWindow并显示）。InitializeShell的默认实现不做任何事情，可以删除。
protected override void InitializeShell()
{
Application.Current.MainWindow = (Window)this.Shell;
Application.Current.MainWindow.Show();
}

4.	创建并配置Module Catalog
Bootstrapper包含一个ModuleCatalog属性。
UnityBootstrapper类的CreateModuleCatalog方法的基本实现返回一个ModuleCatalog实例，可以重写这个方法用一个不同的IModuleCatalog实例来替代。
MefBootstrapper类的CreateAggregateCatalog方法的基本实现返回一个AggregateCatalog实例。
无论是UnityBootstrapper 还是MefBootstrapper，都会在Run方法中调用CreateModuleCatalog并用它的返回值来设置它的ModuleCatalog属性。

 
5.	配置Module Catalog
UnityBootstrapper	实现ConfigureModuleCatalog方法来配置模块。
MefBootstrapper	实现ConfigureAggregateCatalog方法来配置模块。
protected override void ConfigureModuleCatalog()
{
base.ConfigureModuleCatalog();
ModuleCatalog moduleCatalog = (ModuleCatalog)this.ModuleCatalog;
moduleCatalog.AddModule(typeof(HelloWorldModule.HelloWorldModule));
}


6.	创建并配置Container
配置容器的过程注册各种核心服务，你可以另外组合程序相关的特定功能的服务。
A.	Creating and Configuring the Container in the UnityBootstrapper
UnityBootstrapper类的CreateContainer方法简单的创建和返回一个UnityContainer的实例，大部分情况下不需要更改这个方法。UnityBootstrapper类的ConfigureContainer方法的默认实现注册了一系列Prism的核心服务。可以通过传递false参数给Bootstrapper.Run方法来关闭默认的服务注册，然后重写ConfigureContainer方法提供自己的实现来注册类型/服务。

B.	Creating and Configuring the Container in the MefBootstrapper
MefBootstrapper类的CreateContainer方法做了多件事情，
首先它创建一个AssemblyCatalog和CatalogExportProvider。CatalogExportProvider允许MefExtensions程序集提供各种Prism类型的默认导出，同样你可以重写这个方法来实现其他的类型注册。CreateContainer使用CatalogExportProvider创建并返回一个CompositionContainer实例。大部分情况下不需要更改这个方法。
在创建完容器之后，需要配置容器。MefBootstrapper类的ConfigureContainer方法的默认实现注册了一系列Prism的核心服务。
(Note:Mef中所有的Prism服务都被作为单例被导入到容器中，以便在程序全程访问)


7.	重写App文件的OnStartup方法，创建Bootstrapper并调用Run方法来初始化程序。
Managing Dependencies Between Components
Key Decision: Choosing a Dependency Injection Container

Untiy有而MEF不具备的能力：
•	它可以Resolve没有注册过的具体类型
•	Resolve开放的泛型
•	使用拦截（Interception）来捕获对象的调用并附加功能
MEF有而Unity不具备的能力：
•	可以发现目录中的程序集
•	使用XAP文件下载以及目录发现
•	当发现新类型时可以重组属性和集合
•	自动导出继承类
•	随.NET框架一起部署
Considerations for Using the Container
•	考虑通过容器来注册和解析组件是否合适：
o	需要创建巨大数量的对象时不应该使用容器来创建，会造成性能问题。
o	有许多或者深层的引用时，容器的创建也会带来巨大消耗。
o	如果一个组件没有任何依赖并且不是其他类型的依赖，则不应该放入容器。
o	如果一个组件有一组必须的依赖并且不会改变，则不应该放入容器。

•	考虑一个组件的生命周期应该是单例或者类型：
o	如果一个组件是一个全局服务，作为一个资源的资源管理者，比如记录日志的服务，那么它应该被注册为一个单例。
o	如果一个组件给多个消费者提供共享的状态，那么它应该被注册为一个单例。
o	如果一个被注入的类型在每次被需要注入的时候都要提供一个新的实例，那么它应该被作为类型注册。比如，每个View都可能需要一个新的View Model。

•	考虑应该是通过代码还是配置文件来配置容器
o	如果想要集中管理所有不同的服务，则使用配置文件来配置容器。
o	如果想要根据不同的情况来注册特定的服务，则使用代码来配置容器。
o	如果有模块级的服务，考虑用代码来配置，这样只有在载入模块的时候才会注册。
Considerations for Using IServiceLocator 
IServiceLocator 并不是用来成为一个通用目的的容器。容器有不同的使用语意，通常驱动了为什么选择这个容器的决定。所以，应该直接显式地使用某个容器，而不是用IServiceLocator来代替。这是程序开发建议的方式。

In the following situations, it may be appropriate for you to use the IServiceLocator: 
•	You are an independent software vendor (ISV) designing a third-party service that needs to support multiple containers. 
•	You are designing a service to be used in an organization where they use multiple containers. 
 
Modular Application Development
Prism's Support for Modular Application Development
Prism为模块化程序开发以及程序运行时的组件管理提供了支持。Prism支持以下模块化程序开发特性：
•	ModuleCatalog用于注册命名的模块以及每个模块的位置。你可以通过以下方式创建ModuleCatalog：
o	通过在代码中或者XAML中定义模块
o	通过一个目录发现模块，这样你可以载入所有的模块而不需要显式定义在一个集中的目录中
o	通过配置文件定义模块
•	通过陈述性的元数据特性来支持模型的初始化以及依赖
•	与依赖注入容器结合来支持模块之间的松耦合
•	关于模块的载入
o	依赖管理，包括重复和循环检测来确保模块以正确的顺序被载入，并且仅载入和初始化一次
o	根据要求以及后台下载模块，来最小化程序的启动时间，剩余的模块可以在需要的时候在后台载入和初始化

IModule: The Building Block of Modular Applications
一个模块是功能和资源的逻辑集合，它是一种可以被独立开发，测试，部署以及集成到程序的包。一个包可以是一个或者多个程序集。每个模块都有一个中心类，负责初始化模块以及把模块的功能集成到程序中。这个类实现了IModule接口。
（NOTE:一个实现了IModule接口的类出现就足够把这个包认定为一个模块）
IModule接口只有一个方法：Initialize,，在这个方法中你可以实现任何所需的初始化以及集成模块功能到程序中的代码。基于模块的作用，它可以把Views注册到可组合的用户界面，给程序附加额外的服务，或者扩展程序的功能等。
 
Module Lifetime
Prism模块的加载过程包括以下几步：
1.	注册/发现模块。一个特定的程序在运行时将会加载的模块定义在一个模块目录（Module Catalog）中。目录包含将要被加载的模块的信息，它们的位置，以及加载的顺序。
2.	载入模块。包含模块的程序集被载入内存中。这一步可能会需要从远程地址或者一个本地目录来获取模块。
3.	初始化模块。这意味着创建模块类的实例，然后调用他们的Initialize方法。

Module Catalog
ModuleCatalog持有程序可以使用的模块的信息。这个目录本质上是一个ModuleInfo类的集合。每个模块被描述为一个ModuleInfo类，通过模块中的其他特性来记录名字，类型和位置。有几种典型的方式来用ModuleInfo实例填充ModuleCatalog：
•	在代码中注册模块
•	在XAML中注册模块
•	在配置文件中注册模块
•	在一个本地目录或者磁盘发现模块
注册和发现机制基于你的程序所需。使用配置文件或者XMAL文件允许你的程序不需要引用模块。使用目录允许程序不需要在一个文件中指定模块就可以发现他们。

Controlling When to Load a Module
Prism程序可以尽快初始化模块，即一旦可用就初始化，或者当程序需要的时候初始化，即按需初始化。遵循以下准则：
•	程序运行所需的模块必须随程序一起载入并在程序运行时初始化
•	一个包含程序总是经常需要用到的特性的模块，可以在他们变得可用的时候，在后台载入并初始化
•	包含很少会用到的特性的模块（或者是其他模块根据条件所需来使用的辅助模块），可以根据需求来载入和初始化
 
Integrate Modules with the Application
Unity/MefBootstarpper类用于创建和配置模块管理者来发现和载入模块。你可以重写一个配置方法来通过XMAL文件，配置文件或者一个目录位置来注册模块。
使用模块的Initialize方法来把模块集成到程序。这会根据你程序的结构和模块的内容而有所不同。以下是把模块集成到程序所需的常用事情：
•	把模块的Views加入到程序的导航结构。这是使用视图发现或者视图注入来创建可组合的UI程序的共性
•	注册程序级的事件或者服务
•	在程序的依赖注入容器中注册共享的服务

Communicate Between Modules
模块之间的事件应该是松耦合的，模块之间相互通讯是很普遍的。有几种松耦合的通讯模式，每种都有自己的优势。通常，会组合这些模式来创建最终的解决方案。以下是几种模式：
•	松耦合事件。一个模块可以在一个特定事件发生的时候进行广播。其他模块可以注册这些事件，这样他们就可以在事件发生的时候得到通知。松耦合事件是用来在模块之间建立通信的轻量级的方式，因此他们很容易实现。然而，一个重度依赖事件的设计将会变得很难维护，尤其是在多个事件一起被安排发生来实现一个任务的时候。在这种情况下，可能需要考虑使用一个共享服务。
•	共享服务。共享服务是一个可以通过通用接口来访问的类。通常，共享服务通过一个共享程序集来发现，并提供系统级的服务，如授权，日志记录，或者配置。
•	共享资源。如果你不想要模块直接与其他模块通信，可以让他们通过一个共享资源来通信，比如数据库或者一组web服务。

 
Defining a Module 
一个模块是功能和资源的逻辑集合，它是一种可以被独立开发，测试，部署以及集成到程序的包。每个模块都有一个中心类，负责初始化模块以及集成它的功能到程序中。这个类实现了IModule 接口。
public class MyModule : IModule
{
public void Initialize()
{
// Initialize module } }
}
}
实现Initialize方法的方式依赖于你程序的需求。模块类的类型，初始化方式，以及任何模块的依赖都定义在模块目录中。对于目录中的每个模块，模块加载器都会创建模块类的一个实例，然后调用它的Initialize方法。模块根据他们在模块目录中指定的顺序被处理。运行时的初始化顺序基于模块的下载，可用性，以及依赖的满足。
根据你的程序所使用的模块目录的类型，模块的依赖可以通过模块类自身的陈述性特性或者通过在模块目录文件中的陈述性特性来设置。

Registering and Discovering Modules
一个程序可以加载的模块定义在一个模块目录中。Prism模块加载器使用这个模块目录来决定哪个模块可以被加载到程序中，什么时候加载，以及以什么顺序加载。
模块目录由一个实现了IModuleCatalog接口的类来表示。

 
Registering Modules in Code
最基本的模块目录由ModuleCatalog 类提供。你可以使用这个模块目录通过指定模块类型来编程性地注册模块。也可以编程性地指定模块名字和初始化方式。想要直接给ModuleCatalog 类注册模块，调用你程序的Bootstrapper 类的AddModule 方法。
protected override void ConfigureModuleCatalog() 
{
Type moduleCType = typeof(ModuleC);
ModuleCatalog.AddModule(
new ModuleInfo()
{
ModuleName = moduleCType.Name,
ModuleType = moduleCType.AssemblyQualifiedName
});
}

Note:如果你的程序对模块类型有直接的引用，可以使用上述方法来添加类型，否则你需要提供完整的类型名称和程序集的位置。

Registering Modules Using a XAML File 
可以通过在一个XAML文件中陈述性地定义一个模块目录。XAML文件指定了所要创建的模块目录的类型以及添加到这个目录中的模块。通常，.xaml文件作为资源添加到Shell工程。模块目录通过调用Bootstrapper类的CreateFromXaml方法来创建。
protected override IModuleCatalog CreateModuleCatalog()
{
return ModuleCatalog.CreateFromXaml(new 
Uri("/MyProject;component/ModulesCatalog.xaml", UriKind.Relative));
}



 
Registering Modules Using a Configuration File

在WPF中，可以在App.config文件中制定模块信息。这种方式的优点在于，这个文件不与程序一起编译。这使得在运行时增加或者移除模块而不用重新编译程序变得很容易。
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="modules" 
             type="Microsoft.Practices.Prism.Modularity.ModulesConfigurationSection, Microsoft.Practices.Prism"/>
  </configSections>
  <modules>
    <module assemblyFile="ModularityWithUnity.Desktop.ModuleE.dll"
            moduleType="ModularityWithUnity.Desktop.ModuleE, ModularityWithUnity.Desktop.ModuleE, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null"
            moduleName="ModuleE" 
            startupLoaded="false" />
    <module assemblyFile="ModularityWithUnity.Desktop.ModuleF.dll" 
            moduleType="ModularityWithUnity.Desktop.ModuleF, ModularityWithUnity.Desktop.ModuleF, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" 
            moduleName="ModuleF" 
            startupLoaded="false">
      <dependencies>
        <dependency moduleName="ModuleE"/>
      </dependencies>
    </module>
  </modules>
</configuration>

Note:即使你的程序集在全局程序集缓存中或者在程序的同一个目录下，依然需要assemblyFile 特性。这个特性用来影射moduleType 到正确的IModuleTypeLoader 来使用。

在你程序的Bootstrapper 类中，你需要指定这个配置文件作为你的ModuleCatalog的源。通过使用ConfigurationModuleCatalog 类：
protected override IModuleCatalog CreateModuleCatalog()
{
return new ConfigurationModuleCatalog();
}

Note:你依然可以在代码中添加模块到ConfigurationModuleCatalog。通过这样，比如，可以确保你程序一定/必须所需要的功能确实被定义在目录中了。
Discovering Modules in a Directory 

Prism的DirectoryModuleCatalog类允许你指定一个本地目录作为模块目录。这个模块目录会扫描特定的文件夹并搜索定义模块的程序集。使用这种方式，你需要在你的模块类上使用陈述性的特性来指定模块名称以及任何它们所需要的依赖。

protected override IModuleCatalog CreateModuleCatalog()
{
return new DirectoryModuleCatalog() { ModulePath = @".\Modules" };
}

Loading Modules
在创建完ModuleCatalog之后，模块将准备被加载和初始化。模块加载意味着模块程序集从本地磁盘被转换到内存中。ModuleManager 负责协调加载和初始化的过程。

Initializing Modules
在模块加载完之后，他们就被初始化。这意味着模块类的一个实例被创建并且它的Initialize方法被调用。初始化是集成模块到程序这一过程发生的地方。模块初始化可能需要的事情：
•	注册模块的视图到程序。如果你的模块是通过视图发现或者视图注入来参与用户交互界面(UI)的组合，你的模块将需要将它的View或者View Model与相关的Region名字关联起来。
•	注册（监听）程序级别的事件或者服务。通常，程序暴露模块感兴趣的程序特定的服务和/或事件。使用Initialze方法来把模块的功能增加到这些程序级别的事件和服务。
比如，程序可能在它关闭的时候触发一个事件，你的模块可能需要与这个事件交互。也可能你的模块必须提供一些数据给一个程序级别的服务。比如，如果你创建了一个MenuService（它负责增加和移除菜单选项），模块的Initialize方法是你增加正确的菜单项目的地方。

Note:模块实例的生命周期默认是短暂的。在载入过程中调用完Initialize方法之后，
模块实例的引用就被释放。如果你不建立一个对模块实例的强引用链，那么它将会
被垃圾收集器收集。
This behavior may be problematic to debug if you subscribe to events that hold a weak 
reference to your module, because your module just "disappears" when the garbage 
collector runs. 

•	注册类型到一个依赖注入容器。如果你使用一个依赖注入模型比如Unity或者MEF，模块可能需要注册来被程序或者其他模块使用。它也可能请求容器来获取它需要的类型的实例。
Specifying Module Dependencies
模块可能依赖其他模块。如果模块A依赖模块B，模块B必须在模块A之前初始化。ModuleManager 追踪这些依赖并且相应地初始化模块。根据你如何定义模块目录，你可以在代码，配置文件或者XAML中定义你的模块。
Specifying Dependencies in Code

Prism提供陈述性的特性用来创建模块，声明依赖等
[Module(ModuleName = "ModuleA")]
[ModuleDependency("ModuleD")]
public class ModuleA: IModule
{
    ...
}
Specify Dependencies in XAML 
 

Specify Dependencies in Configuration 
    <module assemblyFile="ModularityWithUnity.Desktop.ModuleF.dll" 
            moduleType="ModularityWithUnity.Desktop.ModuleF, ModularityWithUnity.Desktop.ModuleF, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" 
            moduleName="ModuleF" 
            startupLoaded="false">
      <dependencies>
        <dependency moduleName="ModuleE"/>
      </dependencies>
    </module>
 
Loading Modules on Demand
Specifying On-Demand Loading in Code
按需加载模块，你需要在把模块载入模块目录的时候指定他们的InitializationMode属性为OnDemand。
// Boostrapper.cs
protected override void ConfigureModuleCatalog()
{ 
. . .
Type moduleCType = typeof(ModuleC);
this.ModuleCatalog.AddModule(new ModuleInfo()
{
ModuleName = moduleCType.Name,
ModuleType = moduleCType.AssemblyQualifiedName,
InitializationMode = InitializationMode.OnDemand
});
. . .
}
Specifying On-Demand Loading in XAML
    <!-- ModulesCatalog.xaml --> ...
    <module assemblyFile="ModularityWithUnity.Desktop.ModuleE.dll" 
            moduleType="ModularityWithUnity.Desktop.ModuleE, ModularityWithUnity.Desktop.ModuleE, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" 
            moduleName="ModuleE" 
            startupLoaded="false" /> 
...

Specifying On-Demand Loading in Configuration
    <!-- App.config -->
    <module assemblyFile="ModularityWithUnity.Desktop.ModuleC.dll" 
            moduleType="ModularityWithUnity.Desktop.ModuleC, ModularityWithUnity.Desktop.ModuleC, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" 
            moduleName="ModuleC" 
            startupLoaded="false" />

Requesting On-Demand Loading of a Module
在一个模块被声明为按需加载之后，程序可以在需要的时候请求加载模块。想要开始加载模块的代码需要获得一个由Bootstrapper注入容器中的IModuleManager服务的引用。
private void OnLoadModuleCClick(object sender, RoutedEventArgs e)
{
moduleManager.LoadModule("ModuleC");
}

Detecting When a Module Has Been Loaded 
ModuleManager 服务为程序提供了一个事件来追踪当一个模块加载或者加载失败。你可以通过依赖注入IModuleManager接口来获得一个这个服务的引用。

this.moduleManager.LoadModuleCompleted += this.ModuleManager_LoadModuleCompleted;

void ModuleManager_LoadModuleCompleted(object sender, LoadModuleCompletedEventArgs e) 
{ 
    ... 
}

想要保持程序和模块的松耦合，程序应该避免使用这个事件来集成模块和程序。Instead，Initialze方法应该负责处理与程序的集成。
LoadModuleCompletedEventArgs 参数包含一个IsErrorHandled 属性。如果一个模块加载失败并且程序希望阻止ModuleManager 记录错误并且抛出一个异常，可以设置这个属性为true。

Note:在一个模块加载并初始化之后，模块程序集不能被卸载。Prism库不会保持对模块实例的引用，因此初始化完成之后模块类的实例可能会被回收。
 
Modules in MEF 

Note:当使用MEF，MefBootstrapper会使用MefModuleManager。它扩展了ModuleManager并且实现了IPartImportsSatisfiedNotification接口来确保当新的类型通过MEF被注入到容器中的时候ModuleCatalog会被更新。

Registering Modules in Code Using MEF

当使用MEF，你可以在模块类上应用ModuleExport特性来使MEF自动发现这个类型。
[ModuleExport(typeof(ModuleB), InitializationMode = InitializationMode.OnDemand)]
public class ModuleB : IModule
{
...
}

也可以使用AssemblyCatalog类来发现和加载模块，它可以用来发现一个程序集中所有导出的模块类，以及AggregateCatalog类，允许组合多个目录到一个逻辑目录。默认的，Prism的MefBootstrapper类创建一个AggregateCatalog实例。可以重写ConfigureAggregateCatalog方法来注册程序集。
protected override void ConfigureAggregateCatalog()
{
base.ConfigureAggregateCatalog();
var executingAssembly = Assembly.GetExecutingAssembly();
// Use current assembly when looking for MEF exports
this.AggregateCatalog.Catalogs.Add(new AssemblyCatalog(executingAssembly));
this.AggregateCatalog.Catalogs.Add(new AssemblyCatalog(typeof(HelloWorldModule.HelloWorldModule).Assembly));
}

Prism的MefModuleManager的实现同步地持有MEF AggregateCatalog和Prism的ModuleCatalog，因此允许Prism发现通过ModuleCatalog或者AggregateCatalog添加的模块。

Note:MEF广泛地使用Lazy<T>来防止导出的实例化，并且直到使用Value属性的时候才导入。

 
Discovering Modules in a Directory Using MEF
指定一个文件目录来观察含有导出的程序集 ，你需要在模块上使用ModuleExport特性来指定名字和依赖。这可以让模块目录保持实时更新。
protected override void ConfigureAggregateCatalog()
{
base.ConfigureAggregateCatalog();
. . .
DirectoryCatalog catalog = new DirectoryCatalog("DirectoryModules");
this.AggregateCatalog.Catalogs.Add(catalog);
}

Specifying Dependencies in Code Using MEF
// (when using MEF)
[ModuleExport(typeof(ModuleA), DependsOnModuleNames = new string[] { "ModuleD" })]
public class ModuleA : IModule
{
...
}

由于MEF允许你在运行时发现模块，因此你可能会在运行时发现新的依赖。机关你可以与MEF一起使用ModuleCatalog，it is important to remember that the ModuleCatalog validates the dependency chain when it is loaded from XAML or configuration (before any modules are loaded). If a module is listed in the ModuleCatalog and then loaded using MEF, the ModuleCatalog dependencies will be used, and the DependsOnModuleNames attribute will be ignored. 

Specifying On-Demand Loading Using MEF
[ModuleExport(typeof(ModuleA), InitializationMode = InitializationMode.OnDemand)]
public class ModuleA : IModule
{
...
}
 
Implementing the MVVM Pattern
The View Class
通常，Views是Control-derived或者UserControl-derived类。然而，在某些情况下，View可能通过一个数据模版（data template）来表示，它指定UI元素视觉性呈现一个对象。使用数据模版，一个视图设计器可以轻易定义一个view model如何被呈现或者修改默认的视觉呈现而不用修改底层的对象本身。
数据模版可以被看作没有code-behind的View。他们被设计用来绑定一个特定的view model类型，当它需要被呈现在UI上。在运行时，View，即通过数据模版定义的，将会被自动实例化并且将它的DataContext设置为相应的view model。
在WPF中，你可以在程序级别关联一个数据模版到一个View Model类型。WPF会自动应用到这个特定类型的对象上（当它需要呈现在UI上的时候）。

Implementing INotifyPropertyChanged
Prism提供了一个BindableBase基类，它提供了类型安全的方式实现INotifyPropertyChanged接口。
一个继承自这个类的view model类可以通过在属性的setter中调用SetProperty方法来触发属性改变事件。方法会检查后台的值与新设置的值是否相同。如果不同则更新后台的值并触发事件。
public TransactionInfo TransactionInfo
{
get { return this.transactionInfo; }
set
{
SetProperty(ref this.transactionInfo, value);

//Raise propety change for another property
this.OnPropertyChanged(() => this.TickerSymbol);
}
}

Note:这种使用lambda表达式的方式会造成非常微小的性能损失，优点是编译时的类型安全，以及在属性名字改变的时候支持重构。虽然性能损失很小几乎不会影响程序，但是如果有很多通知的时候，可以考虑使用非lambda表达式的重载。
Implementing INotifyCollectionChanged
如果需要提供一个集合给View来做数据绑定，并且你不需要追踪用户对这个集合的选项，也不需要支持对这个集合的过滤，排序和组合，你可以简单的定义一个返回ObservableCollection<T> 实例的引用的属性。
如果你获得一个集合类的引用（比如，从另一个组件或者服务，并且没有实现INotifyCollectionChanged），你可以通过调用以IEnumerable<T>或者List<T>作为参数的构造函数，把这个集合包裹进一个ObservableCollection<T> 实例。

Implementing ICollectionView

你经常需要在View Model自身中对显示在View上的集合中的items有更好的控制，或者追踪用户对这个集合中的items的交互。比如，你可能需要集合中的items根据实现在view model中的表现逻辑来过滤或者排序，或者你需要对当前选中的项保持追踪以使实现在view model中的commands可以作用在当前选中的item上。

WPF提供了多种实现了ICollectionView接口的类型来支持这种需求。这个接口提供了属性和方法来支持一个集合被过滤，排序或者组合，并且允许追踪或改变当前的选中项。

Note:在WPF中，一个集合视图（Colletion View）在任何时候一个控件绑定到一个集合的时候就会自动创建。

View Model应该实现一个只读属性，返回一个ICollectionView引用，这样View中的控件可以绑定到这个属性并与它交互。所有继承自ItemsControl基类的WPF控件都可以自动与ICollectionView类交互。

public class MyViewModel : BindableBase
{
public ICollectionView Customers { get; private set; }
public MyViewModel(ObservableCollection<Customer> customers )
{
// Initialize the CollectionView for the underlying model
// and track the current selection.
Customers = new ListCollectionView(customers);
Customers.CurrentChanged +=SelectedItemChanged;
}



private void SelectedItemChanged(object sender, EventArgs e )
{
Customer current = Customers.CurrentItem as Customer;
...
}
}


Commands
View Model可以以Command Method或者Command Object（一个实现了ICommand接口的对象）来实现命令。WPF中某些控件支持命令并提供一个Command属性用来绑定到一个ICommand对象。另外一些情况下，可以使用Command Behavior来把一个控件和一个Command Method或者Command Object关联起来。
Note: Behaviors are a powerful and flexible extensibility mechanism that can be used to encapsulate interaction logic and behavior that can then be declaratively associated with controls in the view. Command behaviors can be used to associate command objects or methods with controls that were not specifically designed to interact with commands. 

Implementing a Task-Based Delegate Command
某些情况下，命令调用长时间操作的代码，它不能阻塞UI线程。对于这种情况，你应该使用DelegateCommand类的FromAsyncHandler方法，它从一个异步处理函数中创建一个新的DelegateCommand实例。

public DelegateCommand SignInCommand { get; private set; }
...
SignInCommand = DelegateCommand.FromAsyncHandler(SignInAsync, CanSignIn);

Implementing Command Objects
一个命令对象是一个实现了ICommand接口的对象。这个接口定义了一个Execute方法，封装操作本身，以及一个CanExecute方法，指示命令是否可以执行。两个方法都带单个参数作为命令的参数。
public class QuestionnaireViewModel
{
public QuestionnaireViewModel()
{
this.SubmitCommand = new DelegateCommand<object>(this.OnSubmit, this.CanSubmit);
}

public ICommand SubmitCommand { get; private set; }
private void OnSubmit(object arg) {...}
private bool CanSubmit(object arg) { return true; }
}

View Model可以通过调用DelegateCommand对象的RaiseCanExecuteChanged方法来指示命令的CanExecute状态发生了变化。这会导致CanExecuteChanged事件被触发。任何绑定到这个命令的UI控件都会得到通知并更新状态。
还有其他一些ICommand接口的实现。Expression Blend SDK提供了一个ActionCommand类，它与DelegateCommand相似，但只支持接受一个Execute委托。Prism还提供了一个CompositeCommand类，它允许一组DelegateCommand一起执行。





 
Data Validation and Error Reporting 
对于一个绑定到控件的属性，View Model或者Model可以通过在属性的setter中拒绝一个将要赋值的错误的值并且抛出一个异常来指示数据验证错误。如果数据绑定的ValidatesOnExceptions属性是true，则WPF的数据绑定引擎会处理异常并显示UI错误提示用户。
然而，以这种方式在属性中抛出异常应该尽可能的避免。一个替代的方式是在你的View Model或者Model类上实现IDataErrorInfo或INotifyDataErrorInfo接口。这些接口允许你的View Model或者Model类在一个或者多个属性上执行数据验证并返回一个错误信息给View来通知错误。

Implementing IDataErrorInfo 
IDataErrorInfo接口给属性验证和错误报告提供了基本支持。它定义了两个只读属性：一个索引器属性，以属性名字作为索引器参数，和一个Error属性。他们都返回一个字符串值。
索引器属性允许ViewModel或者Model类提供特定属性的错误信息。如果返回空字符串或者null，就表示这个属性是合法的。Error属性允许ViewModel或者Model类为整个对象提供一个错误信息。Note，然而这个属性现在不被WPF数据绑定引擎所调用。
IDataErrorInfo索引器属性在绑定的数据属性第一次被显示以及之后无论何时被修改的时候会被访问。由于所有属性改变的时候索引器属性都会被调用，因此你要确保数据的验证快速，有效率。
当View中的绑定属性的控件希望通过IDataErrorInfo接口来做验证，需要在数据绑定上设置ValidatesOnDataErrors属性为true。这可以确保数据绑定引擎会为数据绑定请求错误信息。
<TextBox Text="{Binding Path=CurrentEmployee.Name,
Mode=TwoWay,
ValidatesOnDataErrors=True,
NotifyOnValidationError=True }"/>
 
Implementing INotifyDataErrorInfo 
INotifyDataErrorInfo接口比IDataErrorInfo接口更灵活。它支持给一个属性提供多个错误，异步数据验证以及对象的错误状态变化的时候通知View。
InotifyDataErrorInfo接口定义了一个HasErrors属性，它允许ViewModel指示它是否存在一个（或者多个）属性错误，以及一个GetErrors方法，它允许ViewModel返回特定属性的一组错误信息。
INotifyDataErrorInfo接口同时定义了一个ErrorsChanged事件。它通过允许View或者ViewModel在特定属性的错误状态发生变化的时候使用ErrorsChanged事件来实现异步验证。属性的值可以以多种方式改变，不仅仅通过数据绑定 – 比如，作为一个web服务或者后台计算的结果。ErrorsChanged事件允许ViewModel在发现数据验证错误的时候通知View。
要支持INotifyDataErrorInfo，你需要为每个属性维护一个错误信息的集合。
（Model-View-ViewModel Reference Implementation (MVVM RI)使用ErrorsContainer集合作为示范，它追踪一个对象上的所有验证错误。它同时在错误集合改变的时候触发通知事件。）
From MSDN for  Silverlight  :
这个接口允许数据类自定义验证规则并且暴露验证结果给用户界面。通常实现这个接口来提供异步验证逻辑比如服务端的验证。这个接口同时支持自定义错误对象，每个属性多个错误，跨属性错误以及实例级别的错误。
跨属性的错误即影响多个属性的错误。你可以关联这个错误到一个或者多个受影响的属性，或者你可以把他们作为实例级别的错误。实例级别的错误即影响多个属性或者影响整个实例而不影响一个特定属性的错误。
INotifyDataErrorInfo.HasErrors属性指示实例当前是否有任何验证错误。GetErrors方法返回一个IEnumerable，它包含一个特定属性或者整个实例的验证错误。你可以实现这个方法来报告跨属性的错误（实例级别或者每个受影响的属性）。
一个属性或者实例的IEnumerable错误可以改变，或者用异步验证规则完成之后替代。IEnumerable变化的时候，ErrorsChanged事件一定会发生。事件处理函数可以接受新的HasErrors和GetErrors值来为手影响的属性或者实例更新UI验证反馈。
GetErrors方法返回的验证错误可以是任何类型。然而，如果你实现了一个自定义的错误类型，要确保重写它的ToString方法来返回一个错误信息。Silverlight 在它的默认错误报告中使用这个字符串。

自定义的错误对象在你为用户界面提供自定义的错误报告时非常有用。比如，你可以创建一个报告的Tooltip模版，绑定到一个ErrorLevel（自定义的）属性来用黄色显示警告，红色显示错误。
数据绑定引擎调用GetErrors来获取任何属性或者实例初始化的错误。如果Binding.Mode的值不是OneTime，数据绑定引擎处理ErrorsChanged事件来监听更新。当一个绑定的属性或者实例的错误发生变化的时候，数据绑定引擎调用GetErrors方法来获取更新的错误。
数据绑定引擎使用验证结果来更新这个绑定的Validation.Errors集合。首先数据绑定引擎移除当前绑定属性的已存在的错误（来源于INotifyDataErrorInfo验证）。然后，如果新的值无效，数据绑定引擎为每个GetErrors方法返回的错误增加一个新的错误。
<TextBox Text="{Binding Path=CurrentEmployee.Name,
Mode=TwoWay,
ValidatesOnNotifyDataErrors=True,
NotifyOnValidationError=True }"/>

在属性的setter中验证值。然后增加或者移除错误。
如果错误发生变化，发送ErrorsChanged事件。

Summary :
ErrorsChanged –> HasErrors -> GetErrors
1.	在属性的setter中验证属性的值
2.	在验证的方法中向errors list中增加或者删除错误，如果有增加或者删除，则raise ErrorsChanged事件。
3.	如果没有触发ErrorsChanged事件，当绑定的属性发生变化并发送属性变化通知的时候，HasErrors属性会被调用来检查是否存在错误，如果是true，则调用GetErrors方法。
4.	如果触发ErrorsChanged事件，同样会调用HasErrors属性来检查是否存在错误，如果是true，则调用GetErrors方法。
 
public class MyViewModel : BindableBase,INotifyDataErrorInfo
{
private Dictionary<String, List<String>> errors = new Dictionary<string, List<string>>();

private string _name;
public string Name
{
get { return _name; }
set
{
ValidateName(value);
SetProperty<string>(ref _name, value);
}
}

private void ValidateName(string name)
{
if (name.Equals("error", StringComparison.OrdinalIgnoreCase))
AddError("Name", "Name Error", false);
else
RemoveError("Name", "Name Error");
}

// Adds the specified error to the errors collection if it is not
// already present, inserting it in the first position if isWarning is
// false. Raises the ErrorsChanged event if the collection changes.
public void AddError(string propertyName, string error, bool isWarning)
{
if (!errors.ContainsKey(propertyName))
errors[propertyName] = new List<string>();

if (!errors[propertyName].Contains(error))
{
if (isWarning)
errors[propertyName].Add(error);
else
errors[propertyName].Insert(0, error);

RaiseErrorsChanged(propertyName);
}
}

// Removes the specified error from the errors collection if it is
// present. Raises the ErrorsChanged event if the collection changes.
public void RemoveError(string propertyName, string error)
{
if (errors.ContainsKey(propertyName) && errors[propertyName].Contains(error))
{
errors[propertyName].Remove(error);
if (errors[propertyName].Count == 0)
errors.Remove(propertyName);
RaiseErrorsChanged(propertyName);
}
}

public void RaiseErrorsChanged(string propertyName)
{
(TestCommand as DelegateCommand).RaiseCanExecuteChanged();
if (ErrorsChanged != null)
ErrorsChanged(this, new DataErrorsChangedEventArgs(propertyName));
}

public ICommand TestCommand { get; private set; }

public MyViewModel()
{
Name = "First";
TestCommand = new DelegateCommand(TestMethod,CanTestMethod);
}

private void TestMethod()
{
Name = "Changed";
}

private bool CanTestMethod()
{
return !this.HasErrors;
}

public event EventHandler<DataErrorsChangedEventArgs> ErrorsChanged;

public System.Collections.IEnumerable GetErrors(string propertyName)
{
if (string.IsNullOrEmpty(propertyName) || !errors.ContainsKey(propertyName))
return null;

return errors[propertyName];
}

public bool HasErrors
{
get { return errors.Count > 0; }
}
} 
错误信息Style模版

<Style x:Key="TextErrorStyle" TargetType="{x:Type TextBox}">
<Setter Property="Validation.ErrorTemplate">
<Setter.Value>
<ControlTemplate x:Name="TextErrorTemplate">
<DockPanel LastChildFill="True">
<AdornedElementPlaceholder>
<Border BorderBrush="Red"
  BorderThickness="2"/>
</AdornedElementPlaceholder>
<TextBlock Foreground="Red">*</TextBlock>
</DockPanel>
</ControlTemplate>
</Setter.Value>
</Setter>
<Style.Triggers>
<Trigger Property="Validation.HasError"
   Value="True">
<Setter Property="ToolTip"
  Value="{Binding RelativeSource={x:Static    RelativeSource.Self},Path=(Validation.Errors)[0].ErrorContent}"></Setter>
</Trigger>
</Style.Triggers>
</Style>
 
Creating the View Model Using a View Model Locator
prism:ViewModelLocator.AutoWireViewModel="True">

Creating a View Defined as a Data Template
一个View可以被定义为一个Data Template并且与一个View Model类型关联。Data Template可以定义为一个资源，或者可以定义在显示View Model的控件中。控件的”Content”是View Model实例，Data Template用来显示。WPF会在运行时自动实例化Data Template并且把它的DataContext设置为View Model。这个技术可以用在ViewModel先实例化，然后才创建View的情况中。




 
Advanced MVVM Scenarios
Composite Commands
CompositeCommand类表示一个由多个子命令组合的命令。它的Execute方法会调用每个子命令的Execute方法，它的CanExecute方法会调用每个子命令的CanExecute方法。默认情况下，一个CompositeCommand只能在所有子命令可执行的时候才能执行。

Registering and Unregistering Child Commands
使用RegisterCommand和UnregisterCommand来注册和卸载方法（子命令）。
CompositeCommand通常定义为一个静态类的静态属性，然后通过一个代理对象来管理，这个代理对象可以注入到容器中，然后在其他地方使用来注册子命令。
public static class StockTraderRICommands
{
private static CompositeCommand submitOrderCommand = new CompositeCommand(true);

public static CompositeCommand SubmitOrderCommand
{
get { return submitOrderCommand; }
set { submitOrderCommand = value; }
}
}

[Export]
[PartCreationPolicy(CreationPolicy.NonShared)]
public class StockTraderRICommandProxy
{
virtual public CompositeCommand SubmitOrderCommand
{
get { return StockTraderRICommands.SubmitOrderCommand; }
}
}
<Button Name="SubmitAllButton" Command="{x:Static inf:StockTraderRICommands.SubmitAllOrdersCommand}">
 
Executing Commands on Active Child Views
通常你的程序UI上有一组子视图，每个视图都有相应的ViewModel，换句话说，可能实现一个或者多个命令。CompositeCommand可以用来表示程序UI中子视图实现的命令，并且负责协调如何在父视图里调用它们。
某些情况下，你可能希望所有可见的视图中的命令被执行。而某些情况下你可能希望只执行活跃的视图中的命令。为了支持这种情况，Prism提供了IActiveAware接口。IActiveAware接口定义了一个IsActive属性，当实现者是活跃的状态时返回true，并且会在活跃状态变化的时候触发IsActiveChanged事件。

你可以在子视图或者ViewModel中实现这个接口。它主要用来追踪某个Region中的子视图的活跃状态。一个视图是否活跃取决于特定的Region控件中负责协调视图的Region Adapter。比如在Tab控件中，会有一个Region Adapter会将当前选中的tab设置为active。

DelegateCommand类也同样实现了IActiveAware接口。CompositeCommand可以被配置来估算子命令们（DelegateCommands）的活跃状态（附加于CanExecute状态） - 通过在构造函数中给monitorCommandActivity参数传递true。当这个参数被设为true，CompositeCommand类会在计算每个子命令DelegateCommand的CanExecute方法的返回值的时候同时评估这个子命令的活跃状态，同样，在执行子命令的CanExecute方法的时候也会。

当monitorCommandActivity参数被设为true时，类会表现出以下行为：
•	CanExecute.  只有在所有活跃的命令可执行的时候返回true。不活跃的子命令不会被考虑进去。
•	Execute.  执行所有活跃的命令。不活跃的子命令不会被考虑进去。

通过在ViewModel上实现IActiveAware接口，你可以在Region中的子视图的活跃状态变化的时候得到通知。当子视图的活跃状态变化的时候，你可以更新子命令的活跃状态。

 
Interaction Triggers and Commands

另一种使用命令的方式是，使用Interaction Trigger和InvokeCommandAction。

<i:Interaction.Triggers>
<i:EventTrigger EventName="Click">
<i:InvokeCommandAction Command="{Binding TestCommand}"/>
</i:EventTrigger>
</i:Interaction.Triggers>

使用这种方式可以在任何控件上附加交互触发器。尤其在你希望附加命令到一个没有实现ICommandSource接口的控件时特别有用，或者当你希望在另一个事件（而不是Command属性关联的默认事件）上调用命令的时候。如果你想要给命令提供参数，可以使用CommandParameter属性。

Passing EventArgs Parameters to the Command

Prism同样提供了一个InvokeCommandAction类。它与Blend SDK的InvokeCommandAction不同之处在两点：首先，Prism的InvokeCommandAction会根据命令的CanExecute方法的返回值来更新关联的控件的enabled状态。其次，如果没有设置CommandParameter，Prism的InvokeCommandAction使用父触发器（parent trigger）传递来的EventArgs参数，传递给关联的命令。

有时，你需要传递一个从父触发器传递来的参数给命令，比如，从EventTrigger来的EventArgs。这种情况你不能使用Blend SDK的InvokeCommandAction。TriggerParameterPath参数可以直接将这个参数中的某个属性传递给命令。

<ListBox Grid.Row="1" Margin="5" ItemsSource="{Binding Items}"
   SelectionMode="Single">
<i:Interaction.Triggers>
<i:EventTrigger EventName="SelectionChanged">
<!-- This action will invoke the selected command in the view model and pass the parameters of the event to it. -->
<prism:InvokeCommandAction Command="{Binding 
   SelectedCommand}"
TriggerParameterPath="AddedItems" />
</i:EventTrigger>
</i:Interaction.Triggers>
</ListBox>



 
Retrieving Data and Interacting with Web Services

当与一个web服务或者其他远程访问技术交互的时候，经常会遇到IAsyncResult模式。在这种模式中，相对于调用一个方法，比如GetQuestionnaire，会用另一对方法BeginGetQuestionnaire和EndGetQuestionnaire来代替。要初始化异步调用，使用BeginGetQuestionnaire。要获取结果或者判断是否在执行目标方法的时候有异常抛出，在调用完成之后执行EndGetQuestionnaire。

要决定什么时候调用EndGetQuestionnaire，可以poll完成状态（比如使用while循环），或者（更推荐的）在调用BeginGetQuestionnaire的时候指定一个回调函数。在回调的方式中，你的回调函数会在目标方法完成之后被调用，然后在这个回调中调用EndGetQuestionnaire。

IAsyncResult asyncResult = this.service.BeginGetQuestionnaire(GetQuestionnaireCompleted, null // object state, not used in this example);
private void GetQuestionnaireCompleted(IAsyncResult result)
{
try
{
questionnaire = this.service.EndGetQuestionnaire(ar);
}
catch (Exception ex)
{
// Do something to report the error. }
}
}

在调用End方法（这个例子中，EndGetQuestionnaire）中，任何在执行目标方法的时候抛出的异常都会在这里触发。你需要处理这些异常并可能需要用线程安全的方式通过UI来报告这些异常。如果不处理，则线程会终结并无法再处理结果。

由于响应通常不在UI线程，如果你打算修改任何影响UI状态的东西，你需要在UI线程上调度这个响应，使用线程调度器Dispatcher或者SynchronizationContext对象。在WPF中，通常会使用调度器。

var dispatcher = Application.Current.Dispatcher;

dispatcher.BeginInvoke(new Action(() => bt.Content = "Finished"))
 
User Interaction Patterns

交互（通知用户，或者从用户获取确认信息），在MVVM中有两种普遍的方式。一种是实现一个可以被ViewModel使用的服务，来初始化与用户的交互。另一种是ViewModel触发事件，来暴露与用户交互的企图，View中绑定到这些事件的组件负责管理交互的UI方面。

Using an Interaction Service

在这种方式中，ViewModel依赖于一个交互服务组件来初始化与用户的交互（通过一个message box）。通常ViewModel会对一个交互服务接口有依赖。对这个交互服务的实现的引用可以通过依赖注入或者

Using Interaction Request Objects

使用交互请求对象封装交互请求的细节，它的响应以及通过事件与View的通讯。View注册这些事件来初始化交互的用户体验部分（即UI部分）。View通常将交互的用户体验部分封装进一个行为（Behavior）然后用数据绑定到ViewModel提供的交互请求对象。

Prism库提供了IInteractionRequest接口和InteractionRequest<T>类来支持这种模式。IInteractionRequest接口定义了一个事件来初始化交互。View中的Behaviors绑定到这个接口并注册由它暴露的事件。InteractionRequest<T>类实现了IInteractionRequest接口并且定义了两个Raise方法来允许ViewModel初始化一个交互，并指定请求的context，以及可选的，一个回调委托。

Initiating Interaction Requests from the View Model

InteractionRequest<T>类的Raise方法允许ViewModel初始化交互并且指定一个Context对象（T类型）以及一个回调方法（在交互完成之后调用）。Context对象允许ViewModel传递数据和状态给View，可以在交互界面上使用。如果指定了一个回调方法，Context对象会被传递回ViewModel，这样就可以得到用户的结果。

Prism提供了预定义的Context类用于交互请求。INotification接口用于所有的Context对象。它用来通知用户程序中的重要事件。它提供了两个属性 – Title和Content – 用来显示给用户。通常，通知是单向的，所以它不考虑用户会在交互期间改变这些值。Notification类是这个接口的默认实现。

IConfirmation接口扩展了INotification接口并增加了第三个属性 – Confirmed –  用来指示用户确认或拒绝操作。Confirmation类提供了IConfirmation实现，用来实现MessageBox类型的交互，来从用户那获取yes/no响应。你可以自定义一个实现INotification接口的Context类，封装任何你希望在交互中支持的数据和状态。
 
使用InteractionRequest<T>类，ViewModel类将会创建一个InteractionRequest<T>类的实例，并定义只读属性来允许View数据绑定到这个实例。当ViewModel想要初始化交互请求，调用Raise方法，传递Context对象，以及可选的，一个回调委托。

Using Behaviors to Implement the Interaction User Experience

由于交互请求对象代表一个逻辑的交互，交互的实际用户体验定义在View中。Behaviors经常用来为交互封装用户体验，这允许UI设计器选择一个合适的Behavior并绑定到ViewModel的交互请求对象。

View必须被设置来检测一个交互请求事件，然后为请求显示合适的视图。当特定的事件发生的时候用Tirggers初始化操作。

标准的由Blend提供的EventTrigger可以用来监听一个交互请求事件，通过绑定ViewModel暴露的交互请求对象。然而，Pirsm库定义了一个自定义的EventTrigger，名为InteractionRequestTrigger，它自动连接IInteractionRequest接口的合适的Raised事件。这减少了所需XMAL代码的数量，并减少了无意输入的错误的事件名字的可能性。

在事件触发后，InteractionRequestTrigger将会调用特定的操作。Prism库为WPF提供了PopupWindowAction类，它现实一个pop-up窗口给用户。当窗口显示的时候，它的DataContext被设置为交互请求的Context参数。使用PopupWindowAction类的WindowContent属性，你可以制定在这个popup窗口里现实的内容。窗口的title绑定到Context的Title属性。

Note:默认，PopupWindowAction类现实的特定类型的pop-up窗口依赖于Context对象的类型。对于一个Notification对象，会显示DefaultNotificationWindow，而对于Confirmation对象，会显示DefaultConfirmationWindow 。DefaultNotificationWindow现实一个简单的pop-up窗口显示通知，而DefaultConfirmationWindow还包含Accept和Cancel按钮来捕捉用户的响应。你可以通过PopupWindowAction类的WindowContent属性指定一个自定义的pop-up窗口来重写这个行为。
可以自定义一个继承自PopupWindowAction类的类型，然后重写它的GetWindow方法来返回一个自定义类型和风格的窗口类。

Note: PopupWindowAction类有三个重要的属性，IsModal，设置窗口是否是modal，CenterOverAssociatedObject，用来设置窗口是否基于父窗口居中。以及WindowContent，显示窗口的内容，如果不指定，则会用默认的DefaultConfirmationWindow窗口内容显示。

 
//自定义一个窗口类

public class CustomPopupWindow : PopupWindowAction
{
protected override Window GetWindow(INotification notification)
{
Window wrapperWindow = new CustomPopup();
wrapperWindow.DataContext = notification;
this.PrepareContentForWindow(notification, wrapperWindow);
return wrapperWindow;
}

protected override void PrepareContentForWindow(INotification notification, Window wrapperWindow)
{
IInteractionRequestAware interactionAware = wrapperWindow.DataContext as IInteractionRequestAware;
if (interactionAware != null)
{
interactionAware.Notification = notification;
interactionAware.FinishInteraction = () => wrapperWindow.Close();
}
}

}




//作为窗口的DataContext

public class SendMessageViewModel : BindableBase, IConfirmation, IInteractionRequestAware
{
.........
private void SendMessage()
{
this.Confirmed = true;
this.FinishInteraction();
}
}


//在View中添加一个行为，绑定ViewModel的交互请求对象

<i:Interaction.Triggers>
<prism:InteractionRequestTrigger SourceObject="{Binding  
SendMessageRequest}">
<CustomPopup:CustomPopupWindow IsModal="True" />
</prism:InteractionRequestTrigger>
</i:Interaction.Triggers>


 

//在ViewModel中创建一个交互请求对象，并暴露为属性用于绑定到View，在任何方法中调用这个对象的Raise方法就能初始化交互。

private readonly InteractionRequest<SendMessageViewModel> sendMessageRequest;

public ChatViewModel()
{
this.sendMessageRequest = new 
InteractionRequest<SendMessageViewModel>();
}

public IInteractionRequest SendMessageRequest
{
get { return this.sendMessageRequest; }
}

private void SendMessage(object obj)
{
var contact = this.CurrentContact;

SendMessageViewModel viewModel = new SendMessageViewModel();
viewModel.Title = "Send message to " + contact.Name;

this.sendMessageRequest.Raise(viewModel, async(sendMessage) =>
{
if (sendMessage.Confirmed)
{
this.SendingMessage = true;

。。。
}
});
}


 
Advanced Construction and Wire-Up

通常，定义ViewModel为View的依赖，这样，在View被构造（使用容器）的时候，它自动实例化需要的ViewModel。相应地，任何ViewModel依赖的组件和服务也会被容器实例化。在ViewModel成功实例化之后，View将它设置为DataContext。


Creating the View and View Model Using MEF

使用MEF，你可以通过import特性来指定View所依赖的ViewModel，并指定相应的ViewModel类型通过export特性来实例化。可以通过属性或者构造函数参数导入ViewModel。

[Export]
public class ShellViewModel : BindableBase
{
...
}

A.
[Import]
ShellViewModel ViewModel
{
set { this.DataContext = value; }
}

B.
public Shell()
{
InitializeComponent();
}

[ImportingConstructor]
public Shell(ShellViewModel viewModel) : this()
{
this.DataContext = viewModel;
}


Note:MEF和Unity都可以使用属性或者构造器注入。然而，你会发现使用属性注入会更简单因为你不需要维护两个构造函数。设计时工具，如VS和Expression Blend，要求控件有一个默认无参的构造函数来显示设计器。任何你定义的额外的构造函数都要确保默认构造函数被调用，这样View才能通过InitializeComponent方法正确的被初始化。


Creating the View and View Model Using Unity

使用Unity和MEF主要的不同在于，Unity中类型通常不是在运行时隐式的发现，相反的，你需要在容器中注册他们。

通常你会在ViewModel上定义一个接口，这样，ViewModel的特定类型就可以与View解耦。


IUnityContainer container;
container.RegisterType<ShellViewModel>();


A.
[Dependency]
ShellViewModel ViewModel
{
set { this.DataContext = value; }
}

B.
public Shell()
{
InitializeComponent();
}

public Shell(ShellViewModel viewModel) : this()
{
this.DataContext = viewModel;
}


var view = container.Resolve<Shell>();











Creating the View and View Model Using an External Class

通常，你会发现定义一个控制器类或者服务类来协调View和ViewModel的初始化过程非常有用。这种方式可以用在依赖注入容器比如MEF或者Unity，也可以用在当View显式创建它所需的ViewModel时。

尤其在程序应用导航的时候特别有用。在这种情况中，控制器与一个占位符控件或者Region关联，并且协调View的构造和定位到占位符或者Region。

比如，一个服务类可以通过一个容器创建View，并将它显示在页面上。

private void NavigateToQuestionnaireList()
{
// Ask the UI service to go to the "questionnaire list" view.
this.uiService.ShowView(ViewNames.QuestionnaireTemplatesList);
}

UI Service与一个占位符控件关联，它封装了所需的View的创建过程，并协调它在UI上的显示。

public void ShowView(string viewName)
{
var view = this.ViewFactory.GetView(viewName);
this.MainWindow.CurrentView = view;
}



















Composing the User Interface
Region

Regions在Prism库中通过RegionManager，Regions以及RegionAdapters实现。

Region Manager

RegionManager类负责创建和维护宿主控件的一组Regions。RegionManager使用一个控件-特定的适配器（adapter），它关联一个新的region到宿主控件。

 

Region, control, and adapter relationship 


RegionManager可以在代码或者XAML中创建Regions。RegionManager.RegionName附加属性用来在XAML中创建一个Region（通过在宿主控件中应用这个附加属性）。

程序可以包含一个或者多个RegionManager的实例。你可以指定在哪个RegionManager中注册Region。这在你想要在视图树中移除控件，但不想在附加属性的值被删除之后清除Region，很有帮助。

RegionManager提供了一个RegionContext附加属性来允许它的Regions共享数据。


Region Implementation

Region是一个实现了IRegion接口的类。术语region，代表一个容器，它可以持有被表示在UI中的动态数据。Region允许Prism库将包含在模块中的动态内容放置到一个预定义的占位符中。

一个Region可以包含零个或者多个项。基于Region管理的宿主控件的类型，一个或者多个项可以可见。


View Composition

View Discovery

在视图发现中，你在RegionViewRegistry中设置Region名字和View的类型的关系。当一个Region被创建，这个region查找所有与它关联的ViewTypes，并自动实例化和加载相应的Views。因此，在视图发现中，你不许显式控制Region中的View何时被加载和显示。

View Injection

在视图注入中，你的代码包含对一个Region的引用，然后编程性地对它增加一个View。通常，会在模块初始化或者作为用户行为的结果来执行。代码通过名字在RegionManager中查询一个特定的Region，然后在它之中注入Views。通过视图注入，可以对视图何时载入和显示有更多的控制。同时还可以从Region中移除Views。然而，通过视图注入，你不能往Region中增加一个还没有创建的View。

Navigation

导航APIs简化了视图注入的过程，通过一个URI来导航到一个Region。导航API初始化视图，把它加入到Region，然后激活它。另外，导航API允许在一个Region中向前向后导航。

 
When to Use View Discovery vs. View Injection

为Region选择哪种视图载入策略依赖于程序的需求和Region的功能。

在以下情况使用视图发现：
•	需要自动载入视图的时候
•	View的单个实例会被载入到Region中的时候

在以下情况使用视图注入：
•	程序使用导航（Navigation）APIs.
•	你需要显式或者编程地控制一个View什么时候被创建和现实，或者你需要从一个Region中移除视图，比如，作为程序逻辑的结果，或者导航的结果。
•	你需要在一个Region中显示相同的View的多个实例，每个实例绑定到不同数据的时候。
•	你需要控制添加到Region中是View的哪一个实例的时候。比如，你想要添加一个客户详细信息的View到一个特定的客户详细信息Region。
Adding a Region in XAML

<ItemsControl prism:RegionManager.RegionName="{x:Static inf:RegionNames.MainToolBarRegion}"

Adding a Region by Using Code

IRegionManager regionManager = ServiceLocator.Current.GetInstance<IRegionManager>();
RegionManager.SetRegionManager(this.ActionContent, regionManager);
RegionManager.SetRegionName(this.ActionContent, "ActionRegion");



Displaying Views in a Region When the Region Loads

使用视图发现的方式，模块可以为一个特定的命名的位置注册视图（ViewModel或presentation models）。当这个位置被显示的时候（运行时），任何这个位置注册的视图都会被自动创建和显示。

模块在一个注册表（registry）中注册视图。父视图查询注册表来发现被注册于一个命名位置的视图。在它们被发现之后，父视图通过把他们添加到占位符控件上来放置这些视图。

After the application is loaded, the composite view is notified to handle the placement of new views that have been added to the registry. 

Prism库定义了一个标准的注册表，RegionViewRegistry，来为命名的位置注册视图。
要在一个Region中显示视图，需要在RegionManager中注册视图。你可以直接在Region中注册一个视图类型，这种情况下，视图将会由依赖注入容器构造，并在宿主控件载入之后添加视图到这个Region。
// View discovery
this.regionManager.RegisterViewWithRegion("MainRegion", typeof(EmployeeView))

可选的，你可以提供一个委托来返回一个视图。
// View discovery
this.regionManager.RegisterViewWithRegion("MainRegion", () => this.container.Resolve<EmployeeView>());
 
Displaying Views in a Region Programmatically

在视图注入方式中，视图由管理他们的模块编程性地从一个命名的位置添加和移除。模块可以注册表来查找一个位置然后编程性地注入视图。为了确保注册表中的位置可以一致性地访问，每个命名的位置都遵循一个通用接口，用来注入视图。

Prism库定义了一个标准注册表，RegionManager，以及一个标准接口，IRegion，用来访问这些位置。

要使用视图注入来给Region添加一个View，从RegionManager中获取Region，然后调用Add方法。使用视图注入，视图只在它被添加到一个Region之后被显示，这可以在模块载入之后或者用户完成一个预定义的操作之后发生。

// View injection
IRegion region = regionManager.Regions["MainRegion"];
var ordersView = container.Resolve<OrdersView>();
region.Add(ordersView, "OrdersView");
region.Activate(ordersView);


Navigation

Region导航是视图注入的一种。当一个导航请求被执行，它会尝试在Region中定位一个满足请求的视图。如果不能找到匹配的视图，它调用容器创建对象，然后注入到目标区域并激活它。

this.regionManager.RequestNavigate(RegionNames.SecondaryRegion, new Uri("/NewsReaderView", UriKind.Relative));


 
Ordering Views in a Region

默认的，视图根据他们注册和添加到Region的顺序来显示。

为了允许视图对自己进行排序，Prism库提供了ViewSortHint特性。这个特性包含一个Hint属性，它允许视图声明一个它在Region中如何排序的提示。有排序提示特性的视图会优先于那些没有的视图。同样，那些没有声明排序提示特性的视图根据他们注册和添加到Region的顺序来显示。

如果想要改变视图的排序，Region类提供了一个SortComparison属性，可以设置自定义的Comparison<object>委托方法来排序。要注意的是，Region的Views和ActiveViews属性的顺序会反映到UI，因为适配器（adapter）比如ItemsControlRegionAdapter直接绑定到这些属性。一个自定义的Region适配器可以实现自己的排序和过滤，来重写Region排序视图。

[Export] 
[ViewSortHint("01")]
public partial class EmailNavigationItemView


Sharing Data Between Multiple Regions 
Prism提供了多种方法来在视图之间通讯。RegionManager提供了RegionContext属性作为其中一种。
RegionContext在一个Region寄宿的父视图和子视图之间共享数据/上下文的时候很有帮助。RegionContext是一个附加属性。你可以在Region控件上设置上下文的值，这样它就可以被显示在这个Region中的所有的子视图访问。RegionContext可以是任何简单或者复杂的对象，并可以使用数据绑定的值。RegionContext可以用户视图发现或者视图注入中。
<TabControl prism:RegionManager.RegionContext="{Binding          Path=SelectedEmployee.EmployeeId}" ...>

RegionManager.Regions["Region1"].Context = employeeId;

要获取视图的RegionContext，可以使用RegionContext类的GetObservableContext静态方法。它传递视图作为参数，然后访问它的Value属性。
private void GetRegionContext()
{
var EmployeeId = (int)RegionContext.GetObservableContext(this).Value;
}
RegionContext的值可以在视图中简单地赋一个新值给它的Value属性来改变。视图可以通过注册GetObservableContext方法返回的ObservableObject的PropertyChanged事件来获取RegionContext变化的通知。这允许多个视图在RegionContext变化的时候保持一致性。
ObservableObject<object> viewRegionContext = RegionContext.GetObservableContext(this);
viewRegionContext.PropertyChanged += this.ViewRegionContext_OnPropertyChangedEvent;

private void ViewRegionContext_OnPropertyChangedEvent(object sender, PropertyChangedEventArgs args)
{
if (args.PropertyName == "Value")
{
var context = (ObservableObject<object>) sender;
int newValue = (int)context.Value;
}
}


Note: RegionContext是一个附加属性。这意味着它所在的内容对象必须继承自DependencyObject。如果你选择使用数据模版来定义的你视图，内容对象将会表示一个ViewModel或者PersentationModel。如果它们需要获取RegionContext，你需要继承DependencyObject基类。

 
Creating Multiple Instances of a Region

Scoped Region只在视图注入中可用。在一个视图需要拥有它自己的Region实例的时候使用他们。视图使用附加属性定义Regions，自动继承自父RegionManager。通常，这是注册在Shell窗体中的全局RegionManager。如果程序创建这个视图的多个实例，每个实例都会尝试用父RegionManager注册它的Region。RegionManager仅允许独特的命名Regions，因此重复注册会导致错误。

使用Scoped Region，这样每个视图都会拥有它自己的RegionManager，并且它的Regions会使用这个RegionManager来注册，而不是使用父RegionManager。

想要为一个View创建一个本地的RegionManager，当你添加视图到Region的时候指定应该创建一个新的RegionManager。

IRegion detailsRegion = this.regionManager.Regions["DetailsRegion"];
View view = new View();
bool createRegionManagerScope = true;
IRegionManager detailsRegionManager = detailsRegion.Add(view, null, createRegionManagerScope);


Add方法将会返回新的RegionManager，视图之后可以在本地维护并访问。


 
Navigation
通常，导航意味着UI上的某个控件被移除，同时其他控件被添加。另外一些情况，导航意味着一个或者多个已存在的控件的视觉状态被更新 – 比如，某些控件可能简单的隐藏，同时其他控件显示或展开。相似的，导航也意味着通过控件显示的数据被更新来反映程序的当前状态。所有这些情况都可以被视为导航，因为用户界面被更新来反映用户当前的任务和程序当前的状态。

Navigation in Prism

通过视图树中已存在的控件的状态变化完成的导航，被称为基于状态的导航（state-based navigation）。
通过在视图树中添加或者移除元素来完成的导航，被称为基于视图的导航（view-based navigation）。

State-Based Navigation

在基于状态的导航中，视图通过ViewModel中的状态变化或者通过用户在视图本身中的交互来更新。在这种style的导航中，视图的状态被更新，而不是用另一个视图代替这个视图。

这种风格的导航适用于以下情况：
•	视图需要以不同的style或者格式来显示相同的数据或者功能。
•	视图需要根据ViewModel内部的状态来更新它的布局或者style。
•	视图需要在视图上下文中初始化有限的与用户的modal或者非modal的交互。

这种风格的导航不适用于在UI需要显示不同的数据给用户，或者用户需要执行不同的任务的情况。在这些情况中，最好实现分隔的视图（以及ViewModel），来呈现数据或任务，然后使用基于视图的导航在他们之间进行导航。相似的，也不适用于UI的状态变化是大量且复杂的，因为视图的定义会变的巨大并难以维护。这种情况也应该使用基于视图的导航。

Displaying Data in Different Formats or Styles

视图呈现相同的数据，但是以不同的视觉表示方式（比如style），ViewModel不需要参与导航。在这种情况中，导航完全由视图自身处理。

可以使用Blend的DataStateBehavior数据绑定来实现。

xmlns:i="http://schemas.microsoft.com/expression/2010/interactivity"              xmlns:ei="http://schemas.microsoft.com/expression/2010/interactions"


<i:Interaction.Behaviors>
<ei:DataStateBehavior Binding="{Binding IsChecked, 
ElementName=ShowAsListButton}"
Value="True"
TrueState="ShowAsList" FalseState="ShowAsIcons"/>
</i:Interaction.Behaviors>

绑定到控件，视觉状态在ShowAsList和ShowAsIcons之间切换。

Reflecting Application State

也可以绑定到ViewModel的某个属性。

<ei:DataStateBehavior Binding="{Binding ConnectionStatus}"
Value="Available"
TrueState="Available" FalseState="Unavailable"/>


View-Based Navigation

基于视图的导航通常会有以下难题：
•	导航的目标 – 视图将要添加或者移除的宿主控件或容器 – 在添加或移除视图的时候不同地处理导航，或者他们以不同的方式呈现导航。在大多数情况中，导航目标可能会是一个简单的Frame或者ContentControl，被导航的视图将会简单的被显示在这些控件中。然而，还有些情况是，导航操作的目标是不同类型的容器空间，比如TabControl或者ListBox控件，在这种情况中，导航可能要求以特殊的方式激活或者选中已存在的视图或者新视图。
•	程序也经常会需要定义试图如何被导航是可辨认的。比如，在一个web程序中，被导航的页面经常直接通过一个URI来辨认。在一个客户端程序中，视图通过类型名字，资源位置或者很多其他方式来辨认。此外，一个可组合的程序，是从松耦合的模块组合而来。独立的视图需要以非耦合并且不依赖模块的方式被辨认。
•	在视图被辨认之后，新视图的实例化和初始化的过程也需要小心协调。这在MVVM中尤其重要。在导航操作过程中，View和ViewModel需要被初始化并通过View的DataContext相互关联。在依赖注入容器程序中，初始化可能需要通过特定的构造机制来完成。
•	The MVVM pattern provides a separation between the application's UI and its presentation and business logic. However, the navigational behavior of the application will often span UI and presentation logic parts of the application. The user will often initiate navigation from within the view, and the view will be updated as a result of that navigation, but navigation will often also need to be initiated or coordinated from within the view model. The ability to cleanly separate the navigational behavior of the application across the view and view model is an important aspect to consider. 


•	程序也经常需要传递参数或者上下文到视图，以使它可以合适地初始化。比如，如果用户导航到一个视图来更新一个特定顾客的详细信息，则顾客的ID或数据需要被传递到这个视图来使它能够显示正确的数据。
•	很多程序还需要小心协调导航来确保某个业务规则被遵守。比如，用户从一个视图离开的时候可能会被提示，来修改不正确的数据，或提交或撤回任何数据的更改。
•	最后，大部分程序允许用户轻易地向前（或者向后）导航到之前显示的视图。相似的，有些程序使用视图或者窗体的队列来实现他们的工作流，来允许用户在他们之间向前或者向后导航，增加或者更新数据，在任务完成之前一次性提交所有的更改。这种情况需要某种历史机制，以使导航的队列可以被存储，替换或者预定义。

Prism Region Overview

对每个指定为一个Region的控件，Prism创建一个Region对象来表示这个region，以及一个RegionAdapter对象，它管理视图在特定空间中的放置和激活。Pirsm库为大部分WPF通用控件提供了RegionAdapter实现。你可以创建一个自定义的RegionAdapter来支持额外的控件或者当你需要定义一个自定义的行为的时候。RegionManager类提供对Region对象的访问。

Region adapter管理在一个关联的region中的视图的集合。一个或者多个视图将会被显示在这个空间中，根据它所定义的布局策略。视图可以被赋于一个名字，以便将来可以取得。Region adapter管理视图在region中的活跃状态。活跃的视图是选中的或者最上层的视图 – 比如，在一个TabControl中，活跃的视图是在选中的tab中显示的视图，在ContentControl中，活跃的视图即当前显示在控件中的视图。

Note:视图的活跃状态在导航中需要考虑。经常，你希望活跃的视图参与导航，以便用户从它离开之前保存数据，或者确认或取消导航操作。


Basic Region Navigation
在一个Region中的导航意味着在这个Region中显示一个新的视图。将要被显示的视图通过一个URI来辨认，默认，即将要创建的视图的名字。你可以编程性地通过定义在INavigateAsync接口中的RequestNavigate方法来初始化导航。
Note:不同于它的名字，INavigateAsync接口并不代表一个后台独立线程的异步导航。相反，INavigateAsync接口代表可以执行虚假-异步（pseudo-asynchronous）导航的能力。RequestNavigate方法可能同步地返回导航操作的完成，或者可能当导航操作仍处在等待期间的时候返回，比如在用户需要确认导航的情况中。通过允许在导航期间指定回调和后续，Prism提供了一个机制来避开在后台线程执行导航的复杂性。

INavigateAsync接口被Region类实现，允许你在这个region中初始化导航。

IRegion mainRegion = ...;
mainRegion.RequestNavigate(new Uri("InboxView", UriKind.Relative));

也可以在RegionManager上调用RequestNavigate方法，指定被导航的region的名字。

IRegionManager regionManager = ...;
regionManager.RequestNavigate("MainRegion", new Uri("InboxView", UriKind.Relative));

默认的，导航URI指定注册在容器中的视图的名字。

使用MEF，可以简单的使用特定的名字导出视图类型。

[Export("InboxView")]
public partial class InboxView : UserControl

在导航中，通过容器或者MEF，特定的视图会被初始化，与它相对应的ViewModel以及其他依赖的服务和组件一起。在视图被初始化完之后，它被添加到特定的Region并激活。

Note：之前的描述介绍了视图优先（view-first）导航，URI指向视图类型的名字，它导出或注册到容器。当视图优先导航，依赖的ViewModel作为视图的依赖被创建。另外一种方式是，使用ViewModel优先导航，导航URI指向ViewModel类型的名字，它导出或注册到容器。ViewModel优先导航在视图被定义为数据模版，或者当你希望你的导航设计不依赖于视图的时候很有用。

RequestNavigate方法同时允许指定一个回调方法，或者委托，它在导航完成之后执行。

private void SelectedEmployeeChanged(object sender, EventArgs e)
{
...
regionManager.RequestNavigate(RegionNames.TabRegion, "EmployeeDetails", NavigationCompleted);
}

private void NavigationCompleted(NavigationResult result){ }

NavigationResult类定义了提供导航操作的信息的属性。Result属性指示导航是否成功。如果导航失败，Error属性提供了在导航期间抛出的任何异常的引用。Context属性提供了对导航URI和任何它包含的参数，以及协调导航操作的导航服务的引用的访问。 
View and View Model Participation in Navigation

在View或者ViewModel（更通常）上实现INavigationAware接口，来允许View和ViewModel参与导航。

Note:During navigation, Prism checks to see whether the view implements the INavigationAware interface; if it does, it calls the required methods during navigation. Prism also checks to see whether the object set as the view's DataContext implements this interface; if it does, it calls the required methods during navigation. 

public interface INavigationAware
{
bool IsNavigationTarget(NavigationContext navigationContext);
void OnNavigatedTo(NavigationContext navigationContext);
void OnNavigatedFrom(NavigationContext navigationContext);
}

IsNavigationTarget方法允许一个已存在（被显示）的View或者ViewModel指示它是否能够处理导航请求。这在你可以重用一个已存在的视图来处理导航操作或者当导航到一个已存在的视图的时候有用。比如，一个视图显示客户信息，可以被更新来现实不同客户的信息。

OnNavigatedFrom和OnNavigatedTo方法在导航期间被调用。如果Region中当前活跃的视图实现了这个接口（或者它的ViewModel），则它的OnNavigatedFrom方法在导航采取行动之前被调用。OnNavigatedFrom方法允许之前的视图保存任何状态或者准备它的失活（
deactivation）或移除。比如，保存用户对web服务或者数据库的任何更改。

如果新创建的视图实现了这个接口（或者它的ViewModel），则它的OnNavigatedTo方法在导航完成之后被调用。OnNavigatedTo方法允许新显示的视图初始化它自身，潜在地使用任何在导航URI中传递的任何参数。

在新视图被实例化，初始化，并添加到目标Region之后，它变成活跃视图，并且之前的视图被失活。有时，你可能希望失活的视图被从Region中移除。Prism提供了IRegionMemberLifetime接口，允许你控制在Region中的视图的生命周期，通过指定失活的视图是否从Region中移除或者简单的标记为失活。

public class EmployeeDetailsViewModel : IRegionMemberLifetime
{
public bool KeepAlive
{
get { return true; }
}
}
IRegionMemberLifetime接口定义了一个只读属性KeepAlive。如果这个属性返回false，则当视图失活的时候它会从Region中移除。由于Region不再拥有对视图的引用，它可被垃圾收集器回收。可以在View或者ViewModel上实现这个接口。尽管IRegionMemberLifetime接口主要意在允许你管理Region中视图的生命周期（当它活跃和失活的时候），在导航期间KeepAlive属性也会在视图在目标Region中激活之后被考虑。

Note:可以显示多个视图的Regions，比如ItemsControl或者TabControl，将会同时显示活跃和非活跃的视图。从这种类型的Regions中移除一个非活跃的视图会导致这个视图从UI移除。


Passing Parameters During Navigation

要实现所需的导航行为，经常需要在导航请求期间指定额外的数据（除了目标视图的名字外）。NavigationContext对象提供了对导航URI，以及指定在它之内或外部的任何参数的访问。你可以在IsNavigationTarget，OnNavigatedFrom和OnNavigatedTo方法之中访问NavigationContext。

Prism提供了NavigationParameters类来帮助指定和获取导航参数。NavigationParameters类维护了一个名字-值对（name-value pairs）的集合（每个参数）。可以作为导航URI的一部分或者传递对象参数来传递参数。

Employee employee = Employees.CurrentItem as Employee;
if (employee != null)
{
var navigationParameters = new NavigationParameters();
navigationParameters.Add("ID", employee.Id);
_regionManager.RequestNavigate(RegionNames.TabRegion, 
new Uri("EmployeeDetailsView" + navigationParameters.ToString(), UriKind.Relative));
}


_regionManager.RequestNavigate(RegionNames.TabRegion, 
new Uri("EmployeeDetailsView", UriKind.Relative,) navigationParameters);


public void OnNavigatedTo(NavigationContext navigationContext)
{
string id = navigationContext.Parameters["ID"].ToString();
ObjectParameter myParameter = navigationContext.Parameters["myObjectParameter"];
}
Navigating to Existing Views





 
Communicating Between Loosely Coupled Components
Prism库提供了以下的通讯方法：
•	Solution commanding : 在用户交互期望一个立即的动作的时候使用
•	Region Context : 在宿主Region中，给宿主和视图之间提供上下文信息的时候使用。这种方式类似于DataContext，但不依赖于它。
•	Shared Services : 调用者可以调用服务上的一个方法，触发一个事件发送信息给接收者。如果之前的方式不可用，可以用这个方式。
•	Event Aggregation : For communication across view models, presenters, or controllers when there is not a direct action-reaction expectation. 


Solution Commanding

Region Context


Shared Services
另一种跨模块的通讯方式是使用共享服务。当模块被载入，它添加它的服务到服务定位器。通常，服务通过一个通用的接口类型从服务定位器中注册和获取。这允许模块使用其他模块提供的服务，而不需要对这个模块有静态的引用。服务的实例跨模块共享，因此你可以在模块之间共享数据和传递消息。
即，使用MEF导出一个服务类，或者使用Unity容器注册服务类。


 
Event Aggregation 
Prism库提供了一个在松耦合的组件之间进行通讯的事件机制。这个机制，基于事件聚合器服务，允许推送者和监听者通过事件来通讯，而不需要直接引用彼此。
EventAggregator提供了多重广播的推送/监听功能。这意味着可以有多个推送者，发送同样的事件，也可以有多个监听者监听相同的事件。
Prism库创建的事件是强类型的。这意味着可以得到编译时的类型检查。EventAggregator允许推送者或监听者定位一个特定的EventBase。同时，允许多重监听/推送。

IEventAggregator
EventAggregator类在容器中作为一个服务被提供，可以通过IEventAggregator接口来获取。EventAggregator负责定位或者创建事件，并在系统中维护一个事件的集合。
public interface IEventAggregator
{
TEventType GetEvent<TEventType>() where TEventType : EventBase;
}

EventAggregator会在第一次访问一个事件的时候构造这个事件（如果它还没有被构造的话）。这使得推送者或监听者不需要关心事件是否能用。

PubSubEvent
连接推送者和监听者的工作由PubSubEvent类完成。这是Pirsm库中EventBase类的唯一实现。这个类维护了一个监听者的集合，并负责把事件分发给监听者。
PubSubEvent类是一个泛型类，它需求装载类型被定义作为泛型的类型。这可以在编译时强迫推送者和监听者提供正确的方法来成功连接事件。
Creating an Event
PubSubEvent<TPayload>意在作为程序或者模块特定的事件的基类。TPayload是事件装载的类型。Payload是在事件被推送的时候将会传递给监听者的参数。

public class TickerSymbolSelectedEvent : PubSubEvent<string> { }
 
Publishing an Event

推送者通过从EventAggregator中获取事件并调用它的Publish方法。要访问EventAggregator，可以使用依赖注入在类的构造函数中添加一个IEventAggregator类型的参数。

this.eventAggregator.GetEvent<TickerSymbolSelectedEvent>().Publish("STOC");


Subscribing to Events
监听者可以使用PubSubEvent类的其中一个Subscribe重载方法来参与一个事件。有多种方式监听一个PubSubEvent。根据以下原则：

•	如果你需要在收到一个事件的时候更新UI元素，在UI线程上监听事件。
•	如果你需要过滤一个事件，在监听的时候提供一个过滤委托。
•	如果你关心关于事件的性能问题，在舰艇的时候考虑使用强引用的委托，然后手动从PubSubEvent注销监听。
•	如果以上的皆不适合，使用默认的监听。

Subscribing on the UI Thread

经常，监听者需要更新UI来响应事件。WPF中，只有一个UI线程，可以更新UI元素。

默认的，监听者在推送者的线程上接收事件。如果推送者在UI线程上发送事件，则监听者可以更新UI。然而，如果推送者的线程是一个后台线程，监听者可能无法直接更新UI元素。这种情况，监听者可能需要使用Dispatcher类调度来在UI线程上更新UI元素。

Pirsm提供的PubSubEvent可以允许监听者自动在UI线程上接收事件。监听者在注册事件的时候指示这个行为：

public void Run()
{
...
this.eventAggregator.GetEvent<TickerSymbolSelectedEvent>().Subscribe(ShowNews, ThreadOption.UIThread);
}

public void ShowNews(string companySymbol)
{
...
}

 
ThreadOption有以下选项：
•	PublisherThread. 在推送者的线程上接收事件。这是默认设置。
•	BackgroundThread. 在.NET的线程池中的一个线程上异步接收事件。
•	UIThread. 在UI线程上接收事件。

要让PubSubEvent在UI线程上推送事件给监听者，EventAggregator必须一开始在UI线程上被构造。


Subscription Filtering

监听者可能不需要处理每个被推送的事件的实例。这种情况，监听者可以使用filter参数。filter参数是System.Predicate<TPayLoad>类型，是一个委托，在事件被推送的时候会被执行，来判断被推送的事件的装载（即参数）是否匹配一组条件，以决定是否调用监听者的回调。

经常，过滤通过一个lambda表达式来提供：

FundAddedEvent fundAddedEvent = this.eventAggregator.GetEvent<FundAddedEvent>();
fundAddedEvent.Subscribe(FundAddedEventHandler, ThreadOption.UIThread, false,
fundOrder => fundOrder.CustomerId == this.customerId);

Note: Subscribe方法返回一个Microsoft.Practices.Prism.Events.SubscriptionToken类型的坚挺标记，可以用来在将来移除对一个事件的监听。当你使用匿名委托或lambda表达式作为回调委托或当你使用不同的过滤条件注册相同的事件处理器的时候，特别有用。

Note:不建议在回调委托中修改装载（参数）对象，因为多个线程可能同时访问这个装载对象。可以让装载对象不可变来避免并发问题。


Subscribing Using Strong References

如果在短时间内发送多个事件，并注意到他们有性能问题，你可能需要使用强委托引用来注册。如果这样做，你需要在销毁（dispose）监听者的时候手动卸载监听。

默认的，PubSubEvent维护一个监听者的处理函数以及监听上的过滤的弱委托引用。这意味着PubSubEvent持有的引用不会阻止垃圾收集器收集监听者。使用弱委托引用使得监听者不需要卸载（解除）舰艇并允许被垃圾收集。

然而，维护这个弱委托引用比一个相应的强引用要慢很多。对于大部分程序来说，对性能的影响几乎不可知，但是如果程序在短时间内推送大量的事件，可能会需要使用强引用。
方法提供一个keepSubscriberReferenceAlive参数来指定强引用。
FundAddedEvent fundAddedEvent = this.eventAggregator.GetEvent<FundAddedEvent>();
fundAddedEvent.Subscribe(FundAddedEventHandler, ThreadOption.UIThread, true,
fundOrder => fundOrder.CustomerId == this.customerId);




Default Subscriptions

对于一个最小化或默认的监听（注册），监听者必须提供一个具有合适签名的回调方法来接收事件通知。


Unsubscribing from an Event

当监听者不再需要接收事件，可以通过使用监听者的处理函数来卸载监听，或者通过监听标记来卸载监听。

FundAddedEvent fundAddedEvent = this.eventAggregator.GetEvent<FundAddedEvent>();
fundAddedEvent.Subscribe(FundAddedEventHandler, ThreadOption.PublisherThread);
fundAddedEvent.Unsubscribe(FundAddedEventHandler);

FundAddedEvent fundAddedEvent = this.eventAggregator.GetEvent<FundAddedEvent>();
subscriptionToken = fundAddedEvent.Subscribe(FundAddedEventHandler, 
ThreadOption.UIThread, 
false, 
fundOrder => fundOrder.CustomerId == this.customerId);
fundAddedEvent.Unsubscribe(subscriptionToken);








