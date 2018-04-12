	InjectionConstructor 
注册类型时，可以作为RegisterType 方法的参数，给注册的类型提供构造函数的参数。
如果容器中只有一个这个参数的类型的实现，则可以不需要指定这个参数。
如果有多个实现，则必须指定类型或传递实例。


public class MyClient
{
private ITenantStore _tenantStore;

public MyClient(ITenantStore tenantStore)
{
_tenantStore = tenantStore;
}
}

container.RegisterType<ITenantStore, TenantStore>("NormalTenant");
container.RegisterType<ITenantStore, SPTenantStore>("SpecialTenant");


a.	
container.RegisterType<MyClient>(new InjectionConstructor(typeof(TenantStore)));
b.	
var norTenant = container.Resolve<ITenantStore>("NormalTenant");
container.RegisterType<MyClient>(new InjectionConstructor(norTenant));



public class MyClient
{
private ITenantStore _tenantStore;

      [InjectionConstructor]
      public MyClient([Dependency("NormalTenant")]ITenantStore tenantStore)
      {
          _tenantStore = tenantStore;
      }
}

container.RegisterType<MyClient>();

 
	InjectionProperty 
注册类型时，作为RegisterType 方法的参数，给注册的类型的属性赋值。
当一个类型的属性需要自动注入时，需要给这个属性加上[Dependency]特性。如果这个属性的类型在容器中有多个不同的实现，则需要在特性上加上标识符[Dependency("NormalTenant")]。
这个标识符是类型在注册时提供的。
container.RegisterType<ITenantStore, TenantStore>("NormalTenant");
container.RegisterType<ITenantStore, SPTenantStore>("SpecialTenant");
public class MyClient
{
public ITenantStore TenantStore{get;set;}
}

var norTenant = container.Resolve<ITenantStore>("NormalTenant");
container.RegisterType<MyClient>(new InjectionProperty("TenantStore", norTenant),


public class MyClient
{
[Dependency("NormalTenant")]
public ITenantStore TenantStore{get;set;}
}

container.RegisterType<MyClient>();
 
	InjectionMethod
同属性注入，注册类型时，作为RegisterType 方法的参数，给注册的类型的方法注入参数并会直接执行方法。
或者在方法上声明[InjectionMethod]特性实现自动注入。
同样，如果有多个类型的实现，可以在注册的时候指定，在方法上声明[InjectionMethod]特性，在参数上声明[Dependency("NormalTenant")]特性。

container.RegisterType<ITenantStore, TenantStore>("NormalTenant");
container.RegisterType<ITenantStore, SPTenantStore>("SpecialTenant");
public class MyClient
{
public ITenantStore TenantStore{get;set;}
public void SendMessageByInjection(ITenantStore tenantStore)
{
tenantStore.GetTenant("SB");
}
}


var norTenant = container.Resolve<ITenantStore>("NormalTenant");

container.RegisterType<MyClient>(
new InjectionProperty("TenantStore", norTenant), 
new InjectionMethod("SendMessageByInjection", norTenant));


public class MyClient
{
[Dependency("NormalTenant")]
public ITenantStore TenantStore{get;set;}

public void SendMessageByInjection([Dependency("NormalTenant")] ITenantStore tenantStore)
{
tenantStore.GetTenant("SB");
}
}

container.RegisterType<MyClient>();

 
	ResolveAll<>
使用ResolveAll<>来获取注册在容器中某个类型的所有实现。他只能取回那些在注册的时候使用RegisterType<>("")重载方法给类型提供了具体名字（标识符）的实现。
IUnityContainer myContainer = new UnityContainer();
myContainer.RegisterType<IMyService, DefaultService>();
myContainer.RegisterType<IMyService, DataService>("Data");
myContainer.RegisterType<IMyService, LoggingService>("Logging");

// Retrieve a list of non-default types registered for IMyService
// List will only contain the types DataService and LoggingService
IEnumerable<IMyService> serviceList = myContainer.ResolveAll<IMyService>();



 
Overrides When Resolving Objects

	ParameterOverride
在Resolve对象的时候对特定的构造函数参数提供值（会覆盖注册时提供的值）。
	PropertyOverride
在Resolve对象的时候对特定的属性提供值（会覆盖注册时提供的值）。
	DependencyOverride		*？
在Resolve对象的时候，对特定的类型提供值，包括构造函数和属性等，所有依赖于给定的类型的对象（通过注入得到的值）都会被新提供的值替代。

public TenantSender(ITenantStore oneITenantStore, string name)
{
    this._oneITenantStore = oneITenantStore;
    this._name = name;
}



container.RegisterType<ITenantStore, TenantStore>();
container.RegisterType<IMessageSender, TenantSender>(new InjectionConstructor(typeof(ITenantStore), "Sender Constructor"));

var sender = container.Resolve<IMessageSender>(new ParameterOverride("name", "Sender Override"));

sender.SendMessage("");

 
Instance Registration
在容器中注册一个类型的单个实例，容器会保持对这个对象的引用，即每次从容器中Resolve这个类型的对象时，得到的都是同一个对象。
StorageAccount account = new StorageAccount();
Container.RegisterInstance(account);

Simple Type Registration
即每次从容器中Resolve这个类型的对象时，都会得到一个新的对象。
container.RegisterType<ISurveyStore, SurveyStore>();
var surveyStore = container.Resolve<ISurveyStore>();

Constructor Injection
如果在容器中注册同一个接口的多个实现，并注册另一个消费对象需要其中某个特定的实现作为构造条件时，可以在注册这个消费对象的时候指定实现的类型。（默认会注入最后一个注册的类型，如下例中，如果只指定特定类型TenantStore来构造MyClient，则会注入SPTenantStore类型）
public class MyClient
{
     private ITenantStore _tenantStore;
     public MyClient(ITenantStore tenantStore)
     {
         _tenantStore = tenantStore;
     }
}

1.
container.RegisterType<ITenantStore, TenantStore>();
container.RegisterType<ITenantStore, SPTenantStore>();
container.RegisterType<MyClient>(new InjectionConstructor(typeof(TenantStore)));

2. 
container.RegisterType<ITenantStore, TenantStore>("NormalTenant");
container.RegisterType<ITenantStore, SPTenantStore>("SpecialTenant");
var norTenant = container.Resolve<ITenantStore>("NormalTenant");
container.RegisterType<MyClient>(new InjectionConstructor(norTenant));


 

public DataTable(StorageAccount account,
IRetryPolicyFactory retryPolicyFactory, string tableName)
{
}
container
.RegisterType<IDataTable<SurveyRow>, DataTable<SurveyRow>>(
new InjectionConstructor(storageAccountType,
retryPolicyFactoryType, Constants.SurveysTableName))
.RegisterType<IDataTable<QuestionRow>, DataTable<QuestionRow>>(
new InjectionConstructor(storageAccountType,
retryPolicyFactoryType, Constants.QuestionsTableName));



 
Registering Open Generics

class MessageQueue<T> : IMessageQueue<T>

container.RegisterType(
typeof(IMessageQueue<>), 
typeof(MessageQueue<>), 
new InjectionConstructor(storageAccountType, retryPolicyFactoryType, typeof(String)));



This approach enables you to resolve the message queue type with any type parameter. The example uses the SurveyAnswerStoredMessage type:

container.Resolve<IMessageQueue<SurveyAnswerStoredMessage>>(…),


 
生命周期管理类

•	TransientLifetimeManager
每次解析类型时创建一个新的对象。RegisterType方法的默认生命周期管理类。

•	ContainerControlledLifetimeManager
创建或者返回单个实例。RegisterInstance方法的默认生命周期管理类。
container.RegisterType<IMessageSender, EmailSender>(new ContainerControlledLifetimeManager());

container.RegisterType<IMessageSender, EmailSender>("other", new ContainerControlledLifetimeManager(), new InjectionConstructor("other name"));

当第一次Resolve一个IMessageSender类型的时候，容器创建一个新的EmailSender对象，并保持对这个对象的引用。之后每次Resolve IMessageSender类型的时候，容器始终会返回之前创建的那个对象的引用。

•	HierarchicalLifetimeManager
类型由父容器注册，但是子容器会解析自己的实例，并保持这个实例的引用。下一次子容器再次创建这个类型的对象时，会返回上一次创建的那个引用。
container.RegisterType<ITenantStore, TenantStore>(new HierarchicalLifetimeManager());

IUnityContainer child1 = container.CreateChildContainer();
IUnityContainer child2 = container.CreateChildContainer();
var tenant1 = child1.Resolve<ITenantStore>();
var tenant2 = child2.Resolve<ITenantStore>();
var tenant3 = container.Resolve<ITenantStore>();

 
•	PerResolveLifetimeManager 
假设有一个类型SurveysController ，他依赖于两个类型：SurveyStore 和SurveyAnswerStore ，而SurveyStore和SurveyAnswerStore都依赖于另一个类型：TenantStore。
当使用TransientLifetimeManager注册TenantStore，并创建SurveysController的时候，他所依赖的SurveyStore 和SurveyAnswerStore会得到各自不同的TenantStore引用。
如果使用PerResolveLifetimeManager 注册TenantStore，并创建SurveysController的时候，他所依赖的SurveyStore 和SurveyAnswerStore会创建同一个TenantStore对象的引用。

•	ExternallyControlledLifetimeManager
ContainerControlledLifetimeManager会创建单个实例并保持引用，它是一个强引用，生命周期随容器决定。ExternallyControlledLifetimeManager会创建并保持单个实例的引用，而它会创建弱引用，你可以直接管理这个对象的生命周期。由于它是一个弱引用，你可以在不再需要它的时候Dispose这个对象。同样的，当容器Dispose的时候，不会Dispose它所创建的这个对象的引用。

•	Per Request Lifetime Management
This lifetime manager is only available for use in Web applications when you’ve added the “Unity bootstrapper for ASP.NET MVC” NuGet package to your project. The PerRequestLifetimeManager class enables the con¬tainer to create new instances of registered types for each HTTP request in an ASP.NET MVC application or an ASP.NET Web API application. Each call to Resolve a type within the context of a single HTTP request will return the same instance: in effect, the Unity container creates singletons for registered types for the duration of the HTTP request.


•	PerThreadLifetimeManager
基于线程来解析对象，所有在同一个线程上解析同一个类型都会得到同一个引用。 
Interception
Interception Type	Interceptor classes
Instance
	InterfaceInterceptor
TransparentProxyInterceptor
Type	VirtualMethodInterceptor

	InterfaceInterceptor
只允许拦截所继承的一个接口中的方法，即在注册类型时指定的接口的方法（如果一个类型继承自多个接口，不会拦截其他接口中的方法）

	TransparentProxyInterceptor 
允许拦截其他接口的方法，缺点是运行时非常缓慢



	VirtualMethodInterceptor 
使用InterfaceInterceptor或者TransparentProxyInterceptor类型，会在运行时动态创建一个代理对象。然而这个代理对象不与目标对象兼容，既不是目标类型的实例，也不是继承自目标类的类型。而使用VirtualMethodInterceptor时，容器会创建一个继承自目标类的类型的对象。（这样你可以以任何方式如同使用原始对象一样来使用这个对象）
 
 

 
 

Instance Interception - InterfaceInterceptor

container.AddNewExtension<Interception>();
container.RegisterType<ITenantStore, TenantStore>(
new Interceptor<InterfaceInterceptor>(),
new InterceptionBehavior<LoggingInterceptionBehavior>(),
new InterceptionBehavior<CachingInterceptionBehavior>());
var tenant = container.Resolve<ITenantStore>();
var result = ten.GetTenant("SB");

 

1．客户端对象调用Container的Reslove方法来获取一个实现ITenantStore接口的对象。容器使用ITenantStore的注册信息来实例化一个TenantStore对象，使用拦截行为（interception behaviors）创建一个管道，并动态生成一个代理TenantStore对象。
2．客户端对象调用TenantStore代理对象的GetTenant方法，传递一个字符串参数（用来标识将要在缓存行为中直接取回的tenant对象）。
3．TenantStore代理对象调用第一个拦截行为中的Invoke方法。Logging拦截行为log调用的细节。
4．然后第一个拦截行为（即LoggingInterceptionBehavior）调用管道中下一个拦截行为的Invoke方法。如果缓存行为中找到了当前这个tenant，则直接跳到第7步。
5．最后一个拦截行为，调用IMethodReturn result = getNext()(input, getNext);的时候就会直接调用原始对象的原始方法，即tenant对象的GetTenant方法。
6. tenant对象把方法的返回值返回给管道里的最后一个拦截行为。（然后最后一个拦截行为把这个值返回给上一个拦截行为，并依次返回到TenantStore代理对象。最后TenantStore代理对象返回tenant对象给客户端对象。）
7.如果缓存拦截行为在它的cache中找到了这个tenant对象，则调用CreateMethodReturn方法在找到的对象上返回方法结果（MethodReturn），否则从调用的tenant对象的方法结果。
8．日志拦截行为记录了由管道中下一个拦截行为生成的调用结果的详细内容，然后返回结果给TenantStore代理对象。最后TenantStore代理对象返回结果给客户端对象。
Type Interception   - VirtualMethodInterceptor

container.AddNewExtension<Interception>();
container.RegisterType<ITenantStore, TenantStore>(
new Interceptor<VirtualMethodInterceptor>(),
new InterceptionBehavior<LoggingInterceptionBehavior>(),
new InterceptionBehavior<CachingInterceptionBehavior>() 
1．客户端对象调用Container的Reslove方法来获取一个实现ITenantStore接口的对象。容器使用ITenantStore的注册信息来实例化一个继承自TenantStore类型的对象，它包含一个带有拦截行为的管道。
2．客户端对象调用TenantStore继承类对象的GetTenant方法，传递一个字符串参数（用来标识将要在缓存行为中直接取回的tenant对象）。
3．TenantStore继承类对象调用第一个拦截行为中的Invoke方法。Logging拦截行为log调用的细节。
4．然后第一个拦截行为（即LoggingInterceptionBehavior）调用管道中下一个拦截行为的Invoke方法。如果缓存行为中找到了当前这个tenant，则跳到第7。
5．最后一个拦截行为，调用IMethodReturn result = getNext()(input, getNext);的时候就会直接调用原始对象的原始方法，即基类TenantStore 类的GetTenant方法。
6. tenant对象把方法的返回值返回给管道里的最后一个拦截行为。（然后最后一个拦截行为把这个值返回给上一个拦截行为，并依次返回到TenantStore代理对象。最后TenantStore代理对象返回tenant对象给客户端对象。）
7.如果缓存拦截行为在它的cache中找到了这个tenant对象，则调用CreateMethodReturn方法在找到的对象上返回方法结果（MethodReturn），否则从调用的tenant对象的方法结果。
8．日志拦截行为记录了由管道中下一个拦截行为生成的调用结果的详细内容，然后返回结果给TenantStore继承类对象。最后TenantStore继承类对象返回结果给客户端对象。
 
Using a Behavior to Add an Interface to an Existing Class
public interface ILogger
{
void WriteLogMessage(string message);
}

container.RegisterType<ITenantStore, TenantStore>(
new Interceptor<VirtualMethodInterceptor>(),
new InterceptionBehavior<LoggingInterceptionBehavior>(),
new InterceptionBehavior<CachingInterceptionBehavior>(),
new AdditionalInterface<ILogger>());

var tenant = container.Resolve<ITenantStore>();
((ILogger)tenant).WriteLogMessage("Message: Write to the log directly...");

在管道中的拦截行为的Invoke方法中提供具体的实现。
class LoggingInterceptionBehavior : IInterceptionBehavior
{
public IMethodReturn Invoke(IMethodInvocation input, GetNextInterceptionBehaviorDelegate getNext)
{
var result = getNext()(input, getNext);

var methodReturn = CheckForILogger(input);
if (methodReturn != null)
{
return methodReturn;
}

return result;
}
private IMethodReturn CheckForILogger(IMethodInvocation input)
{
var result = getNext()(input, getNext);

if (input.MethodBase.DeclaringType == typeof(ILogger)
&& input.MethodBase.Name == "WriteLogMessage")
{
WriteLog(input.Arguments["message"].ToString());
return input.CreateMethodReturn(null);
}
return null;
}
Interception Without the Unity Container
在不使用Container的情况下，可以使用Intercept类来给现有的类型或对象附加拦截行为。
要给一个现有的对象附加拦截行为只能使用ThroughProxy方法，NewInstance方法总是会返回一个新的对象。
In¬stance Interception – ThroughProxy 方法
TenantStore tenantStore = new TenantStore();
ITenantStore proxyTenantStore= Intercept.ThroughProxy<ITenantStore>
(tenantStore,
new InterfaceInterceptor(),
new IInterceptionBehavior[] 
{
new LoggingInterceptionBehavior(), 
new CachingInterceptionBehavior()
});


Type Interception – NewInstance 方法

ITenantStore drivedTenantStore = Intercept.NewInstance<TenantStore>
(new VirtualMethodInterceptor(), 
new IInterceptionBehavior[]
{
new LoggingInterceptionBehavior(),
new CachingInterceptionBehavior()
});
  
Policy Injection
使用Intercept类来给现有的类型或对象附加拦截行为有一个缺点就是，你必须给每一个需要这些行为的类配置拦截器（Interceptor）。然后你可能有其他store类需要支持缓存，以及有更多其他类需要支持日志记录。这个时候可以用另一种方式来实现拦截行为：根据Policy来给对象增加拦截行为。
UnityContainer container = new UnityContainer();
container.AddNewExtension<Interception>();

container.RegisterType<ITenantStore, TenantStore>(
new InterceptionBehavior<PolicyInjectionBehavior>(), 
new Interceptor<InterfaceInterceptor>());

var first = new InjectionProperty("Order", 1);
var second = new InjectionProperty("Order", 2);

container.Configure<Interception>()
.AddPolicy("logging")
.AddMatchingRule<AssemblyMatchingRule>(
new InjectionConstructor(new InjectionParameter("PolicyInjection")))
.AddCallHandler<LoggingCallHandler>(
new ContainerControlledLifetimeManager(), new InjectionConstructor(), first);

container.Configure<Interception>()
.AddPolicy("caching")
.AddMatchingRule<MemberNameMatchingRule>(
new InjectionConstructor(new [] {"Get*", "Save*"}, true))
.AddMatchingRule<NamespaceMatchingRule>(
new InjectionConstructor("PolicyInjection", true))
.AddCallHandler<CachingCallHandler>(
new ContainerControlledLifetimeManager(),new InjectionConstructor(),
second);

var tenant = container.Resolve<ITenantStore>();

var result = tenant.GetTenant("SB");

Console.ReadLine();
 
class LoggingCallHandler : ICallHandler
{
public IMethodReturn Invoke(IMethodInvocation input, GetNextHandlerDelegate getNext)
{
// Before invoking the method on the original target
WriteLog(String.Format("Invoking method {0} at {1}", input.MethodBase, DateTime.Now.ToLongTimeString()));
// Invoke the next handler in the chain
var result = getNext().Invoke(input, getNext);
// After invoking the method on the original target
if (result.Exception != null)
{
WriteLog(String.Format("Method {0} threw exception {1} at {2}", input.MethodBase, result.Exception.Message, DateTime.Now.ToLongTimeString()));
}
else
{
WriteLog(String.Format("Method {0} returned {1} at {2}", input.MethodBase, result.ReturnValue, DateTime.Now.ToLongTimeString()));
}
return result;
}

public int Order
{
get;
set;
}
private void WriteLog(string message)
{

}
}
 
每个Policy都有一个名字（AddPolicy("caching")），以及一个或者多个匹配规则（Matching Rule），来决定什么条件下会使用这个Policy提供拦截行为。
Matching Rules有：
• Assembly name		程序集
• Namespace			命名空间	
• Type			类型
• Tag attribute
• Custom attribute
• Member name		成员名字（如例子中，方法名以Get或Save开头，第二个
				true false参数用来声明是否区分大小写）
• Method signature
• Parameter type
• Property
• Return type

最后在添加CallHandler的时候需要指定参数ContainerControlledLifetimeManager，来确保容器内的handler只有一个实例。第三个参数（此例子中first，second）用来声明在一个对象满足多个匹配规则，有多个handlers时的执行顺序。
AddCallHandler<LoggingCallHandler>(new ContainerControlledLifetimeManager(), new InjectionConstructor(), first);

 
Policy Injection and Attributes
可以在代码或者配置文件中定义Policy。然而另一种方式是，在你的类上使用特性来告诉容器是否要执行一个特定的CallHandler。
UnityContainer container = new UnityContainer();

container.RegisterType<ITenantStore, MyTenantStoreWithAttributes>(
new InterceptionBehavior<PolicyInjectionBehavior>(), 
new Interceptor<InterfaceInterceptor>());

var tenant = container.Resolve<ITenantStore>();
var result = tenant.GetTenant("SB");


class MyTenantStoreWithAttributes : ITenantStore
{
[LoggingCallHandler(1)]
[CachingCallHandler(2)]
public string GetTenant(string tenant)
{
return tenant;
}
}

class LoggingCallHandlerAttribute : HandlerAttribute
{
private readonly int order;
public LoggingCallHandlerAttribute(int order)
{
this.order = order;
}
public override ICallHandler CreateHandler(IUnityContainer container)
{
return new LoggingCallHandler() { Order = order };
}
}  

