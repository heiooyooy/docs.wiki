MEF 编程指南（一）：在应用中托管 MEF
在应用程序中托管（Hosing） MEF 涉及到创建组合容器（CompositionContainer） 的实例，添加可组合的部件（Composable Parts）以及应用程序宿主（Host）本身，然后进行组合（Composing）。
 
下面是托管涉及的步骤。
 
1.创建一个宿主（Host）类。下面的例子我们使用控制台应用程序，宿主（Host）类即 Program 类。
2.添加 System.ComponentModel.Composition 程序集引用。
3.添加以下 using 语句：using System.ComponentModel.Composition。
4.添加 Compose() 方法，创建容器实例，组合宿主。
5.添加 Run() 方法调用 Compose()。
6.在 Main() 方法初始化宿主类。
注意：对于 ASP.NET 或者 WPF 应用程序，宿主类被运行时实例化，这一步骤是没有必要的。
 
代码片段：
 
 
    class Program
    {
        static void Main(string[] args)
        {
            Program p = new Program();
            p.Run();
        }
 
        [Import]
        public IMessageSender MessageSender { get; set; }
 
        public void Run()
        {
            Compose();
            MessageSender.Send("Message Sent");
        }
 
        private void Compose()
        {
            var container = new CompositionContainer();
            container.ComposeParts(this, new EmailSender());
        }
    }
 
 
7.定义一个或多个宿主将会导入的导出点/组件 （Exports）。下面的代码中，我们定义了 IMessageSender 接口。我们也通过申明 [System.ComponentModel.Composition.Export] 特性定义了 EmailSender 可组合部件（Composable Part）用以导出（export） IMessageSender。
 
 
    public interface IMessageSender
    {
        void Send(string message);
    }
 
    [Export(typeof(IMessageSender))]
    public class EmailSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
 
8.在宿主类中为每个导入点（Import）添加 [System.ComponentModel.Composition.Import] 特性，下例中 IMessageSender 作为导入点（import）添加到 Program 类。
 
        [Import]
        public IMessageSender MessageSender { get; set; }
 
9.使用 MEF，我们有多种途径把部件（Part）添加到容器中。一种是直接添加现有的可组合部件（Composable Part）实例，而第二种更常用的，是通过使用目录（Catalogs），我们将在下面部分提到。
 
a.直接添加部件（Parts）到容器中
通过使用 ComposePart 扩展方法在 Compose() 方法中手动添加任意可组合部件（Composable Part）。在下例中，EmailSender 实例连同当前 Program 类的实例添加到容器（Container）。
 
        private void Compose()
        {
            var container = new CompositionContainer();
            container.ComposeParts(this, new EmailSender());
        }
 
b.使用 AssemblyCatalog 添加到容器
 
通过使用目录（Catalog），容器会自动处理部件（Parts）的创建，而不用显示添加。为此，在 Compose() 方法创建目录（Catalog）。接着创建解析器（Resolver）目录（Catalog）并且传递给容器构造器（Container Constructor）。
 
下例中 AssemblyCatalog 由传递给构造器（Constructor）的执行程序集（Executing Assembly）创建。我们没有添加 EmailSender 的实例，它会从传递给当前的程序中目录中（Catalog）获取实例。
 
        private void Compose()
        {
            AssemblyCatalog catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
            var container = new CompositionContainer(catalog);
            container.ComposeParts(this);
        }
 
当上面的代码被编译并执行，应用程序将由 IMessageSender 导入点（import）。Send() 方法会被调用在控制台输出“Message Send”。
 
 
using System.ComponentModel.Composition;
using System.ComponentModel.Composition.Hosting;
using System;
using System.Reflection;
 
namespace HostingMefInAnApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            Program p = new Program();
            p.Run();
        }
 
        [Import]
        public IMessageSender MessageSender { get; set; }
 
        public void Run()
        {
            Compose();
            MessageSender.Send("Message Sent");
        }
 
        private void Compose()
        {
            AssemblyCatalog catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
            var container = new CompositionContainer(catalog);
            container.ComposeParts(this);
        }
    }
 
    public interface IMessageSender
    {
        void Send(string message);
    }
 
    [Export(typeof(IMessageSender))]
    public class EmailSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
}
 
 
原文地址：
http://mef.codeplex.com/wikipage?title=Hosting%20MEF%20and%20the%20Container&referringTitle=Guide
 
MEF 编程指南（二）：定义可组合部件和契约
可组合部件（Composable Parts）
 
在 MEF 中，一个可组合部件是一个可组合单元。可组合部件导出其他可组合部件需要的服务，并且从其他可组合部件导入服务。在 MEF 编程模型中，可组合部件用 [System.ComponentModel.Composition.Import] 和 [System.ComponentModel.Composition.Export] 特性标识，以便声明导出点和导入点。可组合部件应该包含至少一个导出点。可组合部件要么显式添加到容器或者通过使用目录创建。MEF 访问默认目录识别 Export 特性标识的可组合部件。
 
 
契约（Contacts）
 
可组合部件不直接依赖另一个，相反依赖字符串标识的契约。每个导出点享有一个契约，并且每个导入点申明的他所需的契约。容器利用契约信息在导入点和导出点之间做匹配。如果没有指定契约，MEF 会隐式使用类型的完全限定名作为契约。如果传递了类型，也会使用完全限定名。
 
注意：默认情况下应该通过传递一个类型作为契约，而不是用一个字符串作为契约。尽管契约可以是任意字符串，但是可能导致歧义（Ambiguity）。比如：“Sender”可能与另一个库的“Sender”实现重叠。基于这个原因，如果需要指定字符串的契约，强烈建议契约名应该包括公司名的限定命名空间，例如：“Contoso.Exports.Sender”。
 
以下代码片段，所有导出契约是等价的（Equivalent）。
 
 
    [Export]
    public class Exporter { }
 
    [Export(typeof(Exporter))]
    public class Exporter1 { }
 
    [Export("Chapter02.Exporter")]
    public class Exporter2 { }
 
 
接口/抽象契约
针对可组合部件的一种常见模式是导出接口或者抽象类型，而不是一个具体的类型。这允许导入者完全从特定的导出实现中解耦，这导致关注点的分离。例如：下面可以看到两种导出 IMessageSender 的 Sender 实现。Notifier 类导入 IMessageSender 集合，调用他的 Send() 方法。新的 MessageSender 可以很容易添加到系统。
 
 
 
    [Export(typeof(IMessageSender))]
    public class EmailSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine("Invoke EmailSender Send() method");
            Console.WriteLine(message);
        }
    }
 
    [Export(typeof(IMessageSender))]
    public class TCPSender : IMessageSender
    {
        void IMessageSender.Send(string message)
        {
            Console.WriteLine("Invoke TCPSender Send() method");
            Console.WriteLine(message);
        }
    }
 
    public interface IMessageSender
    {
        void Send(string message);
    }
 
 
 
契约程序集（Contract Assemblies）
 
使用 MEF 构建可扩展应用程序时的常见模式是发布契约程序集。契约程序集是一个简单的仅包含契约类型的程序集，这样扩展者可以使用它来扩展你的程序。通常是接口，但是也可能是抽象类。另外，契约程序集包含导入点使用的元数据（Metadata）视图接口，以及任何自定义的 MEF 导出特性。

 
注意：你必须指定特定的存在的导出接口类型（IMessageSender），否则类型（EmailSender）本身将被导出。
 
原文地址：
http://mef.codeplex.com/wikipage?title=Parts&referringTitle=Guide
 
MEF 编程指南（三）：声明导出
组合部件通过 [System.ComponentModel.Composition.ExportAttribute] 特性声明导出。MEF 有几种不同的方式声明导出，包括在部件层面（Part Level），通过属性（Properties）和方法（Method）声明导出。
 
 
组合部件导出（Composable Part Exports）
 
 
当组合部件需要导出自身时候使用组合部件层面导出。为了组合部件导出自身，如下例代码所示，仅仅利用 [System.ComponentModel.Composition.ExportAttribute] 特性标识组合部件。
 
   [Export]
   public class SomeComposablePart { }
 
 
属性导出（Property Exports）
 
部件也可导出属性。属性导出的优势有几点原因。
•	允许导出密封类（Sealed Types），比如：核心 CLR 类型，或者其他三方类型。
•	允许导出与它的创建过程解耦。比如：导出现有的运行时（Runtime）为你创建的 HttpContext。
•	他们允许在同一个可组合的部件中拥有一系列相关的导出。比如：DefaultSendersRegistry 组合部件导出默认的一组 Senders 作为属性。
 
 
如下例：可能有一个配置类（Configuration Class）导出一个整形（Integer）的“TImeout”契约。
 
 
 
    public class Configuration
    {
        [Export("Timeout")]
        public int Timeout
        {
            get { return int.Parse(ConfigurationManager.AppSettings["Timeout"]); }
        }
    }
 
    [Export]
    public class UsesTimeout
    {
        [Import("Timeout")]
        public int Timeout { get; set; }
 
        public UsesTimeout()
        {
            Compose();
        }
 
        private void Compose()
        {
  	     Container.SatisfyImportsOnce(this);        
	}
    }
 
 
 
方法导出（Method Exports）
方法导出是指部件导出其中一个方法。方法被作为委托导出，并在导出契约中声明指定。方法导出包括下面的许多优势。
•	允许更好的控制导出的内容。比如：规则引擎（Rules Engine）可能导入一组可插拔（Pluggable）的方法导出。
•	规避了调用者对类型的认知情况（调用者无须知道类型的任何详细信息）。
•	They can be generated through light code gen, which you cannot do with the other exports.
 
注意：由于框架限制，方法导出不能超出4个参数。
下面的例子中，MessageSender 类的 Send 方法作为 Action<string> 委托导出。Processor 类导入同样的委托。
 
 
    public class MessageSender
    {
        [Export(typeof(Action<string>))]
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
    [Export]
    public class Processor
    {
        [Import(typeof(Action<string>))]
        public Action<string> MessageSender { get; set; }
 
        public void Send()
        {
            MessageSender("Processed");
        }
     }
 
 
 
 
你也可以使用简单字符约束（Simple String Contract）导出导入方法。例如：下面的“Sender”约束的使用。
 
 
    public class MessageSender
    {
        [Export("MessageSender")]
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
    [Export]
    public class Processor
    {
        [Import("MessageSender")]
        public Action<string> MessageSender { get; set; }
 
        public void Send()
        {
            MessageSender("Processed");
        }
 
        public Processor()
        {
            Compose();
        }
 
        private void Compose()
        {
            //var container = new CompositionContainer();
            //container.ComposeParts(this, new EmailSender());
            AssemblyCatalog catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
            var container = new CompositionContainer(catalog);
            container.ComposeParts(this);
        }
    }
 
 
 
注意：当做方法导出时，必须提供类型或者字符约束名，而不能留空。
 
继承导出
 
MEF 支持基类/接口定义导出，子类会自动继承。这在现有框架，并且不想修改已经存在的客户端代码，又希望得到MEF的优势的时候是理想的做法。System.ComponentModel.Composition.InheritedExportAttribute 特性提供这种能力。例如：ILogger 标识了继承导出的特性。Logger 实现了 ILogger，因此自动实现了 ILogger 的导出。
 
 
    [InheritedExport]
    public interface ILogger
    {
        void Log(string message);
    }
 
    public class Logger : ILogger
    {
        public void Log(string message) { }
    }
 
 
 
发现非公开（Non-Public）组合部件
 
MEF 支持发现公开和非公开的部件。你无须为了这种用法做任何事情。请注意：在 medium/partial trust 环境（包括 Sliverlight）非公开组合将不被支持。
 
 
原文地址：
http://mef.codeplex.com/wikipage?title=Declaring%20Exports&referringTitle=Guide
 
MEF 编程指南（四）：声明导入
组合部件通过 [System.ComponentModel.Composition.ImportAttribute] 特性声明导入。类似于导出，也有几种不同的方法声明导入，即通过：字段（Fields）、属性（Properties）和构造器参数（Constructor Parameters）。
 
 
属性导入（Property Imports）
 
 
为了向属性导入值，使用 [System.ComponentModel.Composion.ImportAttribute] 特性标识。如下例中导入 IMessageSender。
 
        [Import]
        public IMessageSender MessageSender { get; set; }
 
构造器参数（Constructor Parameters）

也可以通过构造器参数指定导入。这意味着为每个导入添加构造器参数，而不必为每个属性添加导入。使用构造器参数导入，遵循以下几点。
 
1. 构造器添加 [System.ComponentModel.Compostition.ImportingConstructorAttribute] 特性 。
2. 为每个导入添加构造器参数。

例如：在 Program 类的构造器中导入 MessageSender
 
     class Program
     {
    	  [ImportingConstructor]
    	  public Program(IMessageSender messageSender) 
    	  {
    	  }
     }



参数导入（Parameter Imports）
有几种不同的方式在构造器上定义导入。
1. 隐式导入 - 默认情况下，容器会使用参数类型确认契约。例如：下面的代码，将使用 IMessageSender 契约。

     class Program
     {
    	  [ImportingConstructor]
    	  public Program(IMessageSender messageSender) 
    	  {
    	  }
     }


2. 显示导入 - 如果想指定导入契约，在相应参数上添加 [System.ComponentModel.Composition.ImportAttribute] 特性。
 
字段导入（Field Imports）
MEF 也支持直接为字段导入值。
        [Import]
        private IMessageSender _messageSender;
 
注意：在完全信任（Full Trust）的时候支持导入或者导出私有成员（字段、属性和方法），但是部分信任（Medium/Partial）可能会出问题。
 
缺省导入（Optional Imports）
 
MEF 允许指定缺省导入。当启用它，如果类型可用容器会提供导出，否则将导入设置为 Default<T>。为了得到一个缺省导入，在导入上设置 AllowDefault=true。如下例：
 
 
	[Export]
	public class OrderController {
  	private ILogger _logger;

  	[ImportingConstructor]
  	public OrderController([Import(AllowDefault=true)] ILogger logger) 
	{
    		if(logger == null)
      		logger = new DefaultLogger();
    		_logger = logger;
  	}
      }

OrderController 缺省导入一个 Logger。如果 Logger 不存在，会设置私有_logger 字段为 DefaultLogger 实例，否则使用导入的 Logger。
 
导入集合（Importing Collections）

除了单一导入以外，也可使用 ImportMany 特性导入集合。这意味着所有特定的契约实例都会被容器导入。
MEF 部件也可以支持重组（Recomposition）。这意味着容器中新的导出变得可用，集合会自动更新为新的集合。例如：下面的 Notifier 类导出 IMessageSender 集合。这意味着如果容器中有3个可用的 IMessageSender 导出，在组合时候会被推送到 Senders 属性。
 
 
 
    public class Notifier
    {
        [ImportMany(AllowRecomposition=true)]
        public IEnumerable<IMessageSender> Senders { get; set; }
 
        public void Notify(string message)
        {
            foreach (IMessageSender sender in Senders)
            {
                sender.Send(message);
            }
        }
    }
 
 

IPartImportsSatisfiedNotification 接口
 
某些情况下，在 MEF 对于类的实例的导入过程完成时候获得通知是非常重要的。如果要获得通知，实现 [System.ComponentModel.Composition.IPartImportsSatisfiedNotification] 接口。这个接口仅有一个方法：在类实例结合完成时候，OnImportsSatisfied 被调用。

public class Program : IPartImportsSatisfiedNotification
 {
    [ImportMany]
    public IEnumerable<IMessageSender> Senders {get; set;}

    public void OnImportsSatisfied() 
    {
      // when this is called, all imports that could be satisfied have been satisfied.
    } 
  }


原文地址：
http://mef.codeplex.com/wikipage?title=Declaring%20Imports&referringTitle=Guide
 
MEF 编程指南（五）：延迟导出
在组合部件的时候，导入将会触发部件（部件集合）的实例化，为原始的请求部件公开必要的导出。对于有些应用程序，推迟实例化 - 并且防止递归组合图（Recursive Composition Down The Graph） - 因为创建长而复杂的对象图（Graph Of Object）的花费是昂贵和不必要的，这可能作为一个重要因素来考虑。
 
这是 MEF 支持延迟导出的动机。为了使用延迟导出，所有需要做的事情是使用导入 [System.Lazy<T>] 直接替换导入 [T] 。如下例代码片段：
 
public class HttpServerHealthMonitor 

{
    [Import]
    public IMessageSender Sender { get; set; }
}

上面的代码，导入声明它依赖于一个契约（IMessageSender）的实现。当 MEF 提供这种依赖的时候，需要创建 IMessageSender的实现和递归这个实现可能的所有依赖（Dependencies）。
 
为了转变为延迟导入，只需用 Lazy<IMessageSender> 替换 IMessageSender：
 public class HttpServerHealthMonitor 

{
    [Import]
    public Lazy<IMessageSender> Sender { get; set; }
}

 
 
 
    class Program
    {
        static void Main(string[] args)
        {
            var monitor = new HttpServerHealthMonitor();
            monitor.Run();
        }
    }
 
    [Export]
    public class HttpServerHealthMonitor
    {
        [Import]
        public Lazy<IMessageSender> Sender { get; set; }
 
        public void Run()
        {
            Compose();
            // 延迟导出，请求 Lazy<IMessageSender> 时，实例化 IMessageSender 导出
            var v = Sender.Value;
            v.Send("test");
        }
 
        private void Compose()
        {
            //var container = new CompositionContainer();
            //container.ComposeParts(this, new EmailSender());
            AssemblyCatalog catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
            var container = new CompositionContainer(catalog);
            container.ComposeParts(this);
        }
    }
 
    [Export(typeof(IMessageSender))]
    public class EmailSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
    public interface IMessageSender
    {
        void Send(string message);
    }
 
 
 
直到真正需要实现实例时，才会延迟实例化。为了获取实例，使用 [Lazy<T>.Value] 属性。
 
原文地址：
http://mef.codeplex.com/wikipage?title=Lazy%20Exports&referringTitle=Guide
 
MEF 编程指南（六）：导出和元数据
声明导出解释了部件导出服务的基础知识和价值（Values）。有时候出于种种原因，导出关联信息是非常必要的。通常用于解释一个通用契约的某个具体实现具有什么样的功能。这可以允许导入约束它所需要的导出，或者导入所有可用的实现，并且在运行时，在使用他们之前检查他们的功能。
 
为导出附加元数据（Attaching Metadata to an Export）
回忆之前介绍的IMessageSender。假设我们有一些实现，他们在实现上有不同，并且对消费它们的对象来说这些不同非常重要。对于我们的示例，消息的传送（Transport）和是否安全（Secure）对于消费者（导入部件）都是重要的信息。
 
使用 ExportMetadataAttribute 特性
我们所需要做的事情是使用 [System.ComponentModel.Composition.ExportMetadataAtrribute] 附加这些信息。
 
    public interface IMessageSender
    {
        void Send(string message);
}

    [Export(typeof(IMessageSender))]
    [ExportMetadata("transport", "smtp")]
    public class EmailSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
    [Export(typeof(IMessageSender))]
    [ExportMetadata("transport", "smtp")]
    [ExportMetadata("secure", null)]
    public class SecureEmailSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
    [Export(typeof(IMessageSender))]
    [ExportMetadata("transport", "phone_network")]
    public class SMSSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
    
 
 
 
 
使用自定义导出特性（Using a Custom Export Attribute）
 
为了使用比 ExportMetadata 更强类型的元数据，需要创建自定义特性并且用 [System.ComponentModel.Composition.MetadataAttribute] 标识。本例中也继承自 ExportAttribute 特性，因而创建了一个自定义导出特性，并且指定了元数据。
 
 
 
    [MetadataAttribute]
    [AttributeUsage(AttributeTargets.Class, AllowMultiple=false)]
    public class MessageSenderAttribute : ExportAttribute
    {
        public MessageSenderAttribute() : base(typeof(IMessageSender)) { }
        public MessageTransport Transport { get; set; }
        public bool IsSecure { get; set; }
    }
 
    public enum MessageTransport
    {
        Undefined,
        Smtp,
        PhoneNetwork,
        Other
    }
 
    public interface IMessageSender
    {
        void Send(string message);
    }
 
 
 
以上，MetadataAttribute 应用于自定义导出特性。下一步是将特性应用到 IMessageSender 实现：

 
    [MessageSender(Transport=MessageTransport.Smtp)]
    public class EmailSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
    [MessageSender(Transport=MessageTransport.Smtp, IsSecure=true)]
    public class SecureEmailSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
    [MessageSender(Transport=MessageTransport.PhoneNetwork)]
    public class SMSSender : IMessageSender
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }
 
 
 

这就是在导出端需要做的全部事情。MEF 机制下依然会填充一个字典（Populating A Dictionary），但是内在的机制对用户来说是不可见的。
 
注意：你也可以创建没有自身导出的元数据特性，通过创建一个使用 MetadataAttribute 标识的特性。在这些情况下，元数据会被添加到有相同成员的应用自定义元数据特性的导出。
 
 
 
导入元数据（Importing Metadata）
导入部件能访问附加到导出的元数据。
使用强类型元数据（Using Strongly-typed Metadata）
为了访问强类型的元数据，通过定义匹配只读属性（名称和类型）的接口创建元数据视图。对于我们示例，像下面的接口：
    public interface IMessageSenderCapabilities
    {
        MessageTransport Transport { get; }
        bool IsSecure { get; }
    }

然后，就可以使用 System.Lazy<T, TMetadata> 类型开始导入，其中 T 是契约类型，TMetadata 是创建的接口。
 
    public class HttpServerHealthMonitor
    {
        [ImportMany]
        public Lazy<IMessageSender, IMessageSenderCapabilities>[] Senders { get; set; }
 
        public void SendNotification()
        {
            foreach (var sender in Senders)
            {
                if (sender.Metadata.Transport == MessageTransport.Smtp && sender.Metadata.IsSecure)
                {
                    var messageSender = sender.Value;
                    messageSender.Send("Server is fine");
 
                    break;
                }
            }
        }
 
 
 



 
使用弱类型元数据（Using Weakly-Typed Metadata）
 
为了用弱类型的方式访问元数据，使用 System.Lazy<T, TMetadata> 类型传递 IDictionary<string, object> 元数据给导入。然后，可以通过 Dictionary 的元数据属性访问元数据。
 
注意：通常，我们建议通过强类型方法访问元数据，然后有些系统需要允许以动态形式访问元数据。
 
 
 
    public class HttpServerHealthMonitor
    {
        [ImportMany]
        public Lazy<IMessageSender, IDictionary<string, object>>[] Senders { get; set; }
 
        public void SendNotification()
        {
            foreach (var sender in Senders)
            {
		if (sender.Metadata.ContainsKey("Transport") &&
		    sender.Metadata["Transport"] == MessageTransport.Smtp && 
                    sender.Metadata.ContainsKey("Issecure") &&      
		     sender.Metadata["IsSecure"] == true)                
		 {
                    var messageSender = sender.Value;
                    messageSender.Send("Server is fine");
                }
            }
        }
 
 
 
元数据过滤和 DefaultValueAttribute 特性（Metadata Filtering and DefaultValueAttribute）
当指定元数据视图（Metadata View）的时候，会触发一个隐式过滤来匹配那些仅包含定义在视图中的元数据属性的导出。你可以使用 System.ComponentModel.DefaultValueAttribute 特性指定一个元数据视图中的属性是非必要的，下面你可以看到，我们在 IsSecure 上指定默认值（Default Value）为（False）。这意味着，如果一个部件导出 IMessageSender，但是没有提供 IsSecure 元数据，也仍将被匹配。
 
    public interface IMessageSenderCapabilities
    {
        MessageTransport Transport { get; }
        [DefaultValue(false)]
        bool IsSecure { get; }
    }
原文地址：
http://mef.codeplex.com/wikipage?title=Exports%20and%20Metadata&referringTitle=Guide
 
MEF 编程指南（七）：使用目录
目录（Catalogs）
 
MEF 特性编程模型的核心价值，拥有通过目录动态地发现部件的能力。目录允许应用程序轻松地使用那些通过 Export Attribute 注册自身的导出。下面列出 MEF 提供的目录。 
 
 
程序集目录（Assembly Catalog）
 
为了发现给定程序集所有导出，需要使用 [System.ComponentModel.Composition.Hosting.AssemblyCatalog]。
 
            var catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly()); 
 


文件目录（Directory Catalog）
 
为了发现目录中所有程序集的所有导出，需要使用 [System.ComponentModel.Composition.Hosting.DirectoryCatalog]。
 

            var catalog = new DirectoryCatalog("Extensions"); 


如果使用相对目录，这就相对于当前 AppDomain 的根目录。

DirectoryCatalog 会一次性扫描目录，但是在目录有变动时候不会自动刷新。然而，你可以实现自己的扫描机制，调用 Catalog 的 Refresh() 方法进行扫描。一旦重新扫描（Rescans），重组（Recomposition）就会发生。
 
            var catalog = new DirectoryCatalog("Extensions");
            // 实现扫描的逻辑
            catalog.Refresh();
 
注意：Silverlight 不支持 DirectoryCatalog。 
 
 

 
聚集目录（Aggregate Catalog）
 
 
当程序集目录和文件目录不能独自地满足要求或者是需要合并目录时，需要使用 [System.ComponentModel.Composition.Hosting.AggregateCatalog]。AggregateCatalog 组合多个目录到单一的目录。一种常见的模式是：添加当前执行的程序集，同时添加第三方扩展的文件目录。你可以传递 Catalogs 集合到 AggregateCatalog 构造器，或者直接添加 到Catalogs 集合，例如：catalog.Catalogs.Add(...)
 
            var catalog = new AggregateCatalog(
                new AssemblyCatalog(Assembly.GetExecutingAssembly()),
                new DirectoryCatalog("Extensions")); 
 

类型目录（Type Catalog）
 
为了发现特定类型集合的所有导出，使用 [System.ComponentModel.Composition.Hosting.TypeCatalog]。
 
 
    var catalog = new TypeCatalog(typeof(type1), typeof(type2), ...);
 

发布目录（DeploymentCatalog） - 适用于 Silverlight
 
Sliverlight 中的 MEF 包含 DeploymentCatalog 用于动态地下载远程的 XAPs。更多参考 DeploymentCatalog 章节。
 
 
为容器（Container）使用目录（Catalog）
 
 
为容器使用目录，简单地把目录传递给容器的构造器。
 
            var catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
            var container = new CompositionContainer(catalog);
 
原文：
http://mef.codeplex.com/wikipage?title=Using%20Catalogs&referringTitle=Guide
 
MEF 编程指南（八）：过滤目录
当使用子容器的时候，基于特定的标准（Specific Criteria）过滤目录是很必要的。比如，基于部件构造策略的过滤器是很常见的。下面的代码片段演示了如何设置这种方式:
 
 
 var catalog = new AssemblyCatalog(typeof(Program).Assembly);
 var parent = new CompositionContainer(catalog);
 
 var filteredCat = new FilteredCatalog(catalog,
  def => def.Metadata.ContainsKey(CompositionConstants.PartCreationPolicyMetadataName) &&
  ((CreationPolicy)def.Metadata[CompositionConstants.PartCreationPolicyMetadataName]) == CreationPolicy.NonShared);
 var child = new CompositionContainer(filteredCat, parent);
 
 var root = child.GetExportedObject<Root>();
 child.Dispose();
 
 
如果 CreationPolicy 作为标准选择部件不能满足需求，你可能想到使用 [System.ComponentModel.Composition.PartMetadataAttribute] 替代。它允许为部件附加元数据，因此可以使用它构建过滤表达式。下面的示例就是 PartMetadata 特性的应用：
 
 [PartMetadata("scope", "webrequest"), Export]
 public class HomeController : Controller
 {
 }  
 
这允许你创建局限于 Web 请求（逻辑）的部件的子容器。请注意：范围边界取决于你的定义，换句话说，MEF 不知道 "webrequest"是什么，所以你不得不创建一些基础代码来在每次Web 请求时创建/回收（Create/Dispose）容器。
 
 
 var catalog = new AssemblyCatalog(typeof(Program).Assembly);
 var parent = new CompositionContainer(catalog);
 
 var filteredCat = new FilteredCatalog(catalog,
  def => def.Metadata.ContainsKey("scope") &&
  def.Metadata["scope"].ToString() == "webrequest");
 var perRequest = new CompositionContainer(filteredCat, parent);
 
 var controller = perRequest.GetExportedObject<HomeController>();
 perRequest.Dispose();
 
 
注意：我们并没有提供 FilteredCatalog 类。下面演示了如何构建一个简单的实现。
 
 
 
public class FilteredCatalog : ComposablePartCatalog, INotifyComposablePartCatalogChanged
{
    private readonly ComposablePartCatalog _inner;
    private readonly INotifyComposablePartCatalogChanged _innerNotifyChange;
    private readonly IQueryable<ComposablePartDefinition> _partsQuery;
 
    public FilteredCatalog(ComposablePartCatalog inner,
                           Expression<Func<ComposablePartDefinition, bool>> expression)
    {
        _inner = inner;
        _innerNotifyChange = inner as INotifyComposablePartCatalogChanged;
        _partsQuery = inner.Parts.Where(expression);
    }
 
    public override IQueryable<ComposablePartDefinition> Parts
    {
        get
        {
            return _partsQuery;
        }
    }
 
    public event EventHandler<ComposablePartCatalogChangeEventArgs> Changed
    {
        add
        {
            if (_innerNotifyChange != null)
                _innerNotifyChange.Changed += value;
        }
        remove
        {
            if (_innerNotifyChange != null)
                _innerNotifyChange.Changed -= value;
        }
    }
 
    public event EventHandler<ComposablePartCatalogChangeEventArgs> Changing
    {
        add
        {
            if (_innerNotifyChange != null)
                _innerNotifyChange.Changing += value;
        }
        remove
        {
            if (_innerNotifyChange != null)
                _innerNotifyChange.Changing -= value;
        }
    }
}

原文地址：
http://mef.codeplex.com/wikipage?title=Filtering%20Catalogs&referringTitle=Guide
MEF 编程指南（九）：部件生命周期
理解 MEF 容器部件生命周期和实现是非常重要的事情。考虑到 MEF着重于可扩展的终端应用程序，这变得尤为重要，因为程序的作者无法在程序上线并且第三方扩展加入的时候对所有部件有完全的掌控权。生命期可以解释为一个部件所期望的“共享性”（transitively, its exports），也就等价于对一个部件创建，关闭或者销毁的控制策略。
 
共享，非共享与所有权（Share，Non Shared and ownership）
 
部件的共享性（Shareability）是通过 PartCreationPolicyAttribute 决定的（类级别的特性）。PartCreationPolicyAttribute 提供以下几种值：
 
•	Shared：部件作者告知 MEF每个容器中最多只有一个此部件的实例。
•	NonShared： 部件作者告知 MEF 每次对于部件导出的请求都将得到一个新的部件实例。
•	Any 或者不支持的值： 部件所有者允许部件用作“Share”或者“NonShared”。
 
可以使用 [System.ComponentModel.Composition.PartCreationPolicyAttribute] 定义创建策略：
 
 
    [PartCreationPolicy(CreationPolicy.NonShared)]
    [Export(typeof(IMessageSender))]
    public class SmtpSender : IMessageSender
    {
        public void Send(string message)
        {
            throw new NotImplementedException();
        }
    }
 
    public interface IMessageSender
    {
        void Send(string message);
    }
 
 
容器总会有他所创建部件的所有权。换言之，所有权绝不会转移给（直接）使用容器实例或者通过（间接）导入的请求者。
导入也可以定义或者约束导入部件的创建策略。你需要做的是为 RequiredCreationPolicy 指定 CreationPolicy 枚举值：
 
    [Export]
    public class Importer
    {
        [Import(RequiredCreationPolicy = CreationPolicy.NonShared)]
        public Dependency Dep { get; set; }
    }
 
这在部件的共享性对导入者非常重要的时候特别有用。默认情况下，RequiredCreationPolicy 被设置成 Any，所以 Shared 和 NonShared 部件都可以提供值。
-	Part.Any	Part.Shared	Part.NonShared
Import.Any	Shared	Shared	Non Shared
Import.Shared	Shared	Shared	No Match
Import.NonShared	Non Shared	No Match	Non Shared
 
注意：当双方都定义为“Any”的时候，结果会是 Shared 部件
 
释放容器（Disposing the container）
 
容器实例通常是容器持有的部件的生命周期持有者。部件实例由容器创建，生命周期受到容器生命周期的限制。结束容器生命周期的途径是 Disposing这个容器。销毁容器的影响有：
•	实现 IDisposable 的部件会调用 Dispose 方法
•	容器中包含的部件引用将会被清除
•	共享部件会被释放和清除
•	容器释放后，延迟导出不会起作用
•	该操作可能会抛出 System.ObjectDisposedException 异常
 
容器和部件引用（Container and parts references）
 
我们相信 .NET 垃圾回收器是做清理最适合的选择。然而，我们也会有需要 -提供一个拥有确定性行为的容器- 的时候。因此，除非满足下面的条件，否则容器将不会保留它所创建的部件的引用：
 
•	部件被标记为 Shared
•	部件实现了 IDisposable 接口
•	一个或多个导入被配置为允许重组
 
对于上述情况，部件引用是保留的。结合实际情况，你可能会有非共享的部件，并且会持续从容器中请求他们，则内存需求很快就会成为一个问题。为了缓解这个问题，应该依靠接下来两节讨论的策略。
 
域操作和早期资源回收（Scoped operations and early reclaim of resources）
 
一些常见应用程序，比如：Web 应用程序（web apps） 和 Windows 服务（windows services）与桌面应用程序（Desk Applications）有很大的区别。他们更多的依靠批处理和短暂的操作。比如，一个Windows服务可能会监听一个文件目录，一旦一个预定义的文件数量到达时，就会开始一个批处理操作来把这些文件转换成另一种格式。Web操作可能会被之前的Web请求操作所限制。
对于这些场景，你应该要么使用子容器（下一节介绍）要么提前释放对象图。后者允许容器释放和清理对象图中 NonShared 部件的引用 - 直到碰到一个Shared 部件为止。
 
为了提前释放对象图，你需要调用 CompositionContrainer 公开的 ReleaseExport 方法： 
 
var batchProcessorExport = container.GetExport<IBatchProcessor>();
 
var batchProcessor = batchProcessorExport.Value;
batchProcessor.Process();
 
container.ReleaseExport(batchProcessorExport);
 
下图描述一个对象图并显示哪些部件会被释放（引用移除，回收），哪些保持原状。
  
 
 
由于 root 部件是 non shared，容器不会保留引用，所以基本上是一个（no-operation）。我们继续贯穿对象图来检查由 root 部件提供的导出。部件1既 non shared 又 disposable，所以部件被回收而且引用从容器移除。同样发生在部件2，however, the export used by Dep is left untouched as it is shared – so other parts may be using it.
 
注意那些深度优先方式实现的遍历图。
Note that the implementation traverses the graph in a depth-first way. 
 
容器层级（Container hierarchies）
 
另一种方法处理同样的问题是使用层级容器。你可以创建容器并把他们连接到父容器，使之成为子容器。请注意，除非你为子容器提供不同的目录，否则这不会起到太大的作用，因为实例化依然会在父容器发生。
 
因此，你需要做的是根据在父容器创建部件还是在子容器中创建部件的条件来过滤目录，或者你应该指定一个全新的目录，公开一组应该由子容器创建的部件。我们期望子容器的生命期是短暂的，创建的部件会提前释放和回收。
 
一种常见的方法是在父容器构建 Shared 部件，并在子容器上构建 Non Shared 部件。因为Shared 部件可能会依赖 Non Shared 部件，此外，主目录必须包括整组部件，反之，子容器应该仅仅包含主目录中过滤的 non  shared 部件。

 
 
获取该主题的更多信心，请参考：过滤目录
 
回收序列

回收序列总是不确定的。这意味你不应该尝试在你的 Dispose 方法上使用导入。例如：
 
 
[Export]
public class SomeService : IDisposable
{
    [Import]
    public ILogger Logger { get; set; }
   
    public void Dispose()
    {
         Logger.Info("Disposing"); // might throw exception!
    }
}
 
 
在 dispose 方法实现中使用导入的 logger 实例可能会出错，因为 ILogger 约定的实现也可能会被回收掉，或者已经被回收了。
 
AddPart/RemovePart
 
不是每个部件都是由容器创建。也可以从容器添加和移除部件。这个过程触发组合（composition ），并可能开始递归的创建新加部件所依赖的其他所有部件。

注意：MEF 永远不拥有你提供的实例的所有权，但是它确实有他自己创建的部件的所有权用以满足实例的导入。
 
 
using System;
using System.ComponentModel.Composition;
using System.ComponentModel.Composition.Hosting;
using System.ComponentModel.Composition.Primitives;
 
class Program
{
    static void Main(string[] args)
    {
        var catalog = new AssemblyCatalog(typeof(Program).Assembly);
        var container = new CompositionContainer(catalog);
        var root = new Root();
 
        // add external part
        container.ComposeParts(root);
 
        // ... use the composed root instance
 
        // removes external part
        batch = new CompositionBatch();
        batch.RemovePart(root);
        container.Compose(batch);
    }
}
 
public class Root
{
    [Import(RequiredCreationPolicy = CreationPolicy.NonShared)]
    public NonSharedDependency Dep { get; set; }
}
 
[Export, PartCreationPolicy(CreationPolicy.NonShared)]
public class NonSharedDependency : IDisposable
{
    public NonSharedDependency()
    {
    }
 
    public void Dispose()
    {
        Console.WriteLine("Disposed");
    }
}
 
 
原文地址：
http://mef.codeplex.com/wikipage?title=Parts%20Lifetime&referringTitle=Guide
 
MEF 编程指南（十）：重组
有些应用程序被设计成在运行时动态地改变。例如，一个新的扩展可能被下载，或者其他的部件由于一些原因变得不可用。MEF 依靠我们称之为重组（Composition）的技术处理这些状况，也就是在初始化组合之后，改变导入的值。
 
一个导入可以通过 [System.ComponentModel.Composition.ImportAttribute] 使用 Allowrecompostion 属性告诉 MEF它支持重组。参考下面的代码：
 
[Export]
public class HttpServerHealthMonitor
{
    [ImportMany(AllowRecomposition=true)]
    public IMessageSender[] Senders { get; set; }
}
 
这告诉 MEF 准备处理重组，如果 IMessageSender的实现的可用性发生变化（要么是一个新的导入变得可用，要么是一个导入变得不可用），该集合应该改变以反应它。一旦一个部件被决定参与重组，它会在任何时候目录中的实现发生变化，或者手动从容器中增加/删除实例的时候得到通知。
（目录中添加或者删除可用的部件的时候，容器就会收到通知并将导入进行重组）
 
重组的注意事项（Caveats of Recompostion）
•	当重组发生的时候，将会用新的 集合/数组 实例替换 集合/数组 实例，不会更新已经存在的实例。在上例中，如果一个新的 IMessageSender 出现，Senders 将会完全被替换为一个新的数组。这是为了更好的满足线程安全。
•	重组支持几乎所有类型的导入：字段、属性和集合，但是不支持构造器参数。
•	如果你的类型实现了 [System.ComponentModel.Compostion.IPartImportsSatisfiedNotification] 接口，每当发生重组， ImportCompleted 也将会被调用。
 
重组与 Silverlight
Silverlight 中重组遵循一个特殊的规则用以支持应用程序分离。获取更多请参考 DeploymentCatalog 主题。 
原文地址：
http://mef.codeplex.com/wikipage?title=Recomposition&referringTitle=Guide
 
MEF 编程指南（十一）：查询 CompositionContainer
CompositionContainer 公开了一部分获取导出、已经导出的对象以及两者集合的重载方法。
 
You need to observe the following behavior shared among these methods overloads – unless noted otherwise. 
•	当请求单一实例的时候，如果没发现任何导入，将会抛出异常。
•	当请求单一实例的时候，如果发现不止一个导入，将会抛出异常。
 
GetExportedValue
 
在下面的代码片段里，我们请求 Root（契约）的实例。
 
var container = new CompositionContainer(new AssemblyCatalog(typeof(Program).Assembly));

Root partInstance = container.GetExportedValue<Root>();
 
如果有一个不同合同名称的导出，你需要使用一个不同的重载：
 
[Export("my_contract_name")]
public class Root
{
}
var container = new CompositionContainer(new AssemblyCatalog(typeof(Program).Assembly));
Root partInstance = container.GetExportedValue<Root>("my_contract_name");
 
GetExport
 
GetExport获取一个导出的延迟实例化的引用。访问导出的 Value 属性将会迫使导出实例的创建。多次调用导出的 Value 属性只会返回同一实例，无论部件拥有 Shared 生命期还是 Non-Shared 生命期。
 
Lazy<Root> export = container.GetExport<Root>();
var root = export.Value; //create the instance.
 
GetExportedValueOrDefault
 
GetExportedValueOrDefault 和 GetExportedValue 的区别在于 GetExportedValueOrDefault 在没有任何匹配的情况下并不会抛出异常。
 
    var root = container.GetExportedValueOrDefault<Root>(); // may return null
 
原文地址：
http://mef.codeplex.com/wikipage?title=Querying%20the%20Composition%20Container&referringTitle=Guide
 
MEF 编程指南（十二）：批量组合
MEF 容器实例并非是不可变的。如果目录支持改变（比如监控目录变化）或者在运行时添加/移除部件，可能发生改变。以前，你不得不做出改动并且调用 CompositionContainer 上的 Compose 方法。在 Preview 4 release上，我们已经介绍对批量组合的支持。
 
批处理包含一系列将被添加 和/或 移除的部件。在执行更改之后，容器自动触发一次组合，更新由改动影响的可组合的导入。
设想一个设置窗口的场景，用户选中或者取消选中一个选项。那些会映射当前的部件或者不在容器中的部件。请求批处理，你将会调用 Compose 方法，如下： 
 
var batch = new CompositionBatch();
batch.AddPart(partInstance1);
batch.AddPart(partInstance2);
batch.RemovePart(part3);
 
container.Compose(batch);
 
对于实际上使用特性编程模型的类型，AttributedModel|Services 上有一些扩展方法用于 CompositionContainer 来允许你在一些常规情况下隐藏 CompositionBatch。 
 
// creates a CompositionBatch and calls AddPart on all the passed parts followed by Compose
container.ComposeParts(partInstance1, partInstance2,... );
// creates a CompositionBatch and calls AddExportedValue<T> followed by Compose.
container.ComposeExportedValue<IFoo>(instanceOfIFoo); 
 
原文链接：
http://mef.codeplex.com/wikipage?title=Composition%20Batch&referringTitle=Guide
 
Diagnosing Composition Problems
Rejection-Related Problems
One of the implications of Stable Composition is that the rejected parts will simply never show up.

Because parts are interdependent, one broken part can cause a chain of other dependent parts to be rejected as well.

 

Finding the root cause of a ‘cascading rejection’ like this can be tricky.

Included in the samples under /Samples/CompositionDiagnostics is a prototype diagnostic library that can be used to track composition problems down.

The two basic functions that are implemented allow the rejection state of a part to be inspected, and the contents of an entire catalog to be dumped along with status and root cause analysis information.

Dump Composition State
For comprehensive diagnostics, the complete composition can be dumped in text format:

 
Dim cat = New AssemblyCatalog(GetType(Program).Assembly)
Using container As New CompositionContainer(cat)
  Dim ci = new CompositionInfo(cat, container)
  CompositionInfoTextFormatter.Write(ci, Console.Out)
End Using

The output contains many interesting things, including ‘primary rejection’ guesses and analysis of common problems like mismatched type identity, mismatched creation policy, and missing required metadata:

 

There’s enough information here to correctly diagnose most common issues.

Find Likely Root Causes
The dump technique above is comprehensive but verbose, and if you have access to the running process in a debugger, the following is more likely to be convenient:

 
Dim fooInfo = ci.GetPartDefinitionInfo(GetType(Foo))

The return value of CompositionInfo.GetPartDefinitionInfo() is an object that gives quick access to all of the same analytical information as the text dump, but relating to the part Foo. The API exposes:

* The part’s rejection state (IsRejected) 
* Whether it is a primary cause of rejection, or if it is rejected because of other cascading rejections (IsPrimaryRejection) 
* Which parts are likely to be the root causes of the part’s rejection (PossibleRootCauses) 
* The state of all imports (ImportDefinitions) 
* For each import, which exports would satisfy the imports (ImportDefinitions..Actuals) 
* For each import, which other exports with the same contract name were not matched, and the reason for each (ImportDefinitions..UnsuitableExportDefinitions)

Debugger Proxies
MEF types like ComposablePartCatalog can be inspected under the debugger: 

 

The mefx Command-Line Analysis Tool
In Preview 7 and later there is an included utility that makes use of the diagnostics routines to print information about parts directly from the command-line.


C:\Users\...\CompositionDiagnostics> mefx /?

  /?

      Print usage.

  /causes

      List root causes - parts with errors not related to the rejection of other parts.

  /dir:C:\MyApp\Parts

      Specify directories to search for parts.

  /exporters:MyContract

      List exporters of the given contract.

  /exports

      Find exported contracts.

  /file:MyParts.dll

      Specify assemblies to search for parts.

  /importers:MyContract

      List importers of the given contract.

  /imports

      Find imported contracts.

  /parts

      List all parts found in the source assemblies.

  /rejected

      List all rejected parts.

  /type:MyNamespace.MyType

      Print details of the given part type.

  /verbose

      Print verbose information on each part.

The /parts switch list all parts in a composition:


C:\Users\...\CompositionDiagnostics> mefx /dir:..\MefStudio /parts

Designers.CSharp.Commands

Designers.BasicComponentFactory

Designers.CSharpFormFactory

...

While the /rejected and /causes switches will print information about rejected parts and suspected root causes respectively.

By specifying the /verbose switch, detailed information about parts can be retrieved:


C:\Users\...\CompositionDiagnostics> mefx /dir:..\MefStudio /type:Designers.BasicComponentFactory /verbose

[Part] Designers.BasicComponentFactory from: DirectoryCatalog (Path="..\MefStudio")

  [Export] Designers.BasicComponentFactory (ContractName="Contracts.HostSurfaceFactory")

  [Import] Contracts.HostSurfaceFactory.propertyGrid (ContractName="Contracts.IPropertyGrid")

    [Actual] ToolWindows.PropertyGridWindow (ContractName="Contracts.IPropertyGrid") from: ToolWindows.PropertyGridWindow from: DirectoryCatalog (Path="..\MefStudio")

  [Import] Contracts.HostSurfaceFactory.Commands (ContractName="System.Void(Contracts.HostSurface)")

    [Actual] Designers.CSharp.Commands.Cut (ContractName="System.Void(Contracts.HostSurface)") from: Designers.CSharp.Commands from: DirectoryCatalog (Path="..\MefStudio")

    [Actual] Designers.CSharp.Commands.Copy (ContractName="System.Void(Contracts.HostSurface)") from: Designers.CSharp.Commands from: DirectoryCatalog (Path="..\MefStudio")

    [Actual] Designers.CSharp.Commands.Paste (ContractName="System.Void(Contracts.HostSurface)") from: Designers.CSharp.Commands from: DirectoryCatalog (Path="..\MefStudio")

It is important to realise that the utility can only analyze MEF assemblies built against a compatible version of MEF; for example, mefx.exe built against the CodePlex drops will not be able to analyze assemblies built against the signed .NET Framework version of MEF, and vice-versa.
