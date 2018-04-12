Rx
Reactive Extensions (Rx) : 使用observable集合和LINQ风格的查询操作来实现异步和基于事件的编程。
数据队列有多种形式，比如从文件或者web服务而来的数据流，web服务请求，系统通知，或者一系列的事件比如用户输入。
Reactive Extensions把所有的这些数据队列表现成可观察的队列（observable sequences）。程序可以监听（subscribe）这些可观察的队列，当有新数据进来的时候接收异步消息。


When Will You Use Rx
Advantages of using Rx
不管是开发传统的桌面应用还是基于web的程序，你都需要实时与异步编程打交道。桌面应用程序可能会需要一个长时间运行的I/O或者UI线程操作，会block其他的活跃线程。Sliverlight禁止使用任何会阻挡线程的方法，你唯一的选择是引入一个异步模型。然而，异步编程模型需要手动管理异常和取消事件等。要组合或者过滤事件，就要自定义难以阅读和维护的代码。
另外，如果你的程序要与多个数据源的数据交互，管理这些交互的传统的方式是为每个数据流定义一个单独的方法或者事件处理函数。比如，一旦用户输入一个字符，一个keydown事件就被推送到你的keydown事件处理函数。你必须在这个处理函数里提供与事件交互的代码，或者与其他所有数据流交互，把数据处理成可用的形式。
如果你需要监听一个事件，你必须创建一个事件处理函数，然后监听事件。
/// Declare an event
public event EventHandler<MouseEventArgs> MouseMove;
/// Publish data
MouseMove(this, args);
///Subscribe to an event
MouseMove += (sender, args) => Display(args)

 
使用Rx，你可以表示多个异步数据流（来自不同的源头，比如：stock quote, tweets, computer events, web service requests，等等），并使用IObserver<T>接口来监听事件流。IObservable<T>接口维护一个可靠的IObserver<T>接口对象的集合，并在任何状态变化的时候推送到集合中的每个对象。你可以使用Observable 类型提供的标准LINQ查询操作来查询Observable sequences。因此你可以轻易地使用这些静态LINQ操作在多个事件上做过滤，映射，聚合，组合以及执行基于时间的操作。同时可以使用Rx提供的扩展方法处理取消和异常。
下面的例子创建了一个ISubject实例（同时继承了IObservable和IObserver）来代表事件流。然后使用相同的对象推送数据和接收监听。
///Declare an observable
public ISubject<MouseEventArgs> MouseMove;
///Publish data
MouseMove.OnNext(args);
///Subscribe to an observable
MouseMove.Subscribe(args => Display(args));
你也可以使用Schedulers来控制什么时候开始监听，以及什么时候推送通知给监听者。

Filtering
.NET基于事件的模型的一个缺点是，你的事件处理函数在任何时候事件触发的时候都会被调用，并且事件一旦被源头发送出来便会到达事件处理函数。想要过滤掉那些你不感兴趣的事件，或者在调用事件处理函数之前转换数据，你必须给事件处理函数增加自定义的过滤逻辑。
拿一个监测鼠标点击的程序作为例子。在当下的事件编程模型中，你需要编写一个以MouseEventArgs作为一个参数的事件处理函数。这个程序可以通过显示一条消息来与事件做交互。在Rx中，这样的点击鼠标的事件会被当作一个关于点击的信息的流。任何时候你点击鼠标，关于这次点击的信息（比如，鼠标位置）就会变成一个流，准备好被处理。在这种模式下，事件s（或者事件流s）非常相似于列表或者其他集合。这意味着你可以用处理集合的技术来处理事件。比如，你可以过滤掉那些在特定区域之外的鼠标点击事件，只在鼠标点击一个特定区域内时显示一条消息。或者你可以在等待一段特定的时间之后告诉用户在这段时间内发生了多少次点击事件。所有这些都可以通过Rx提供的LINQ风格的操作来轻松实现。
在这种模式下，一个函数可以接收一个事件，处理它，然后把处理后的流传出来给程序。这给你带来了当前的编程模型无法提供的便利性。另外，由于Rx在后台执行过滤，同步和转换数据的工作，这使得你的处理函数可以只与它收到的数据做交互。这种cleaner code可以使代码变得容易阅读和维护。


 
Composing
在当前.NET基于事件的模型中，事件不能轻易的被组合。你不能监听多个事件并根据输出来综合所有的结果。在Rx中，程序集实现了各种LINQ操作比如SelectMany, Merge等。这些操作允许你组合多个事件流来返回有意义的结果给监听者。比如，你可以创建一个observable sequence同时监听鼠标点击和鼠标移动事件。这样你就能得到一个相当于鼠标拖拽的事件。

Manipulating Events
在当前.NET基于事件的模型中，事件是不能被存储或者在将来处理来提供给其他服务，程序或者函数的隐藏数据源。如之前讨论的，Rx将事件s表示成一个集合或者对象s，例如：鼠标移动MouseMove事件包含一个指针位置值的集合。得益于observables的first-class object特性，他们可以被作为参数和返回值来传递，或者存到一个变量中。

Unsubscribing from Events
在当前.NET基于事件的模型中，想要使一个事件停止接收通知，你必须显式地取消事件处理函数的注册。Rx通过指定你对一个数据流感兴趣的时间长度来更简单的实现这个任务。比如，当你监听一个表示数据流的observable sequence时，你可以指定你希望监听多久，什么时候监听等（例如：n次的迭代，或者一段特定时间比如“不要在下午3点到5点推送”，或者当其他事件发生的时候）。另外，当你监听一个observable sequence，你可以通过调用Dispose方法来取消监听，因为他们实现了IDisposable接口。




 
Using Rx
Exploring The Major Interfaces in Rx
IObservable<T>/IObserver<T>
Rx通过新的IObservable<T>接口来把异步的，基于事件的数据流作为基于推送的，抽象的observable sequences暴露出来。IObservable<T>是熟悉的基于拉取，可迭代的集合的IEnumerable<T>接口的二重身。它代表一个可以观察的数据源，意味着它可以把数据发送给任何对数据感兴趣的人。它维护了一个实现了IObserver<T>的对象的集合（这些对象代表了感兴趣的监听者），然后在任何状态发生变化的时候通知这些对象。
一个IObservable<T>接口的实现对象可以被视为一个T类型的元素的集合。因此，一个IObservable<int>可以被视为一个整数的集合，这些整数会被推送给监听者。
如之前所述，推送模型的另一半是IObserver<T>接口，它表示感兴趣的监听者，通过一个订阅（subscription）来注册监听感兴趣的数据。随后，observable sequence中的项目会被提交给注册了监听的监听者。
IObservable<T>接口的实现代表发送通知的对象（提供者），IObserver<T>接口的实现代表接收通知的对象（监听者）。
一个IObserver<T>接口的实现被安排用于接收通知，通过把它自己的一个实例传递到IObservable<T>对象的Subscribe方法中。
为了接收observable集合的通知，使用IObservable的Subscribe方法接管一个IObserver<T>对象，这个方法返回一个IDisposable对象作为订阅的结果。它允许你在完成之后清理订阅。通过调用这个对象的Dispose方法来解除订阅并且不会再收到通知。在Rx中你不需要像.NET事件模型一样显式地取消订阅。
Observers支持三个出版（publication）事件。当observable数据源有数据可用时，OnNext方法可以被调用0次或者多次。比如，一个用于鼠标移动事件的observable数据源可以在每次鼠标移动的时候发送出一个Point类型的对象。另外两个方法用于指示完成状态或者错误。
public interface IObservable<out T>
{
     IDisposable Subscribe(IObserver<T> observer);
}
public interface IObserver<in T>
{
      void OnCompleted();            // Notifies the observer that the source has finished 
    sending messages.
      void OnError(Exception error); // Notifies the observer about any exception or error.
      void OnNext(T value);          // Pushes the next data value from the source to the 
    observer.
} 
 
Rx提供了Subscribe的扩展方法，以避免你需要自己实现IObserver<T>接口。Observable sequence的每个出版事件（OnNext，OnCompleted，OnError），你都可以自定义一个委托来被调用。如果不指定，则会触发默认行为。
IObservable<int> source = Observable.Range(1, 5); //creates an observable sequence of 5 
integers, starting from 1
IDisposable subscription = source.Subscribe(
                           x => Console.WriteLine("OnNext: {0}", x), //prints out the value 
      being pushed
                           ex => Console.WriteLine("OnError: {0}", ex.Message),
                           () => Console.WriteLine("OnCompleted"));
你可以把Observable sequence当作一个普通集合。可以在这个集合上调用LINQ操作来实现过滤，组合，重组等操作。
注意：
你不需要自己实现IObservable<T>/IObserver<T>接口。Rx提供了很多内部实现，然后作为Observable和Observer类型的扩展方法暴露出来。
 
Creating and Querying Observable Sequences
Creating and Subscribing to Simple Observable Sequences
你不需要自己手动实现IObservable<T>接口来创建一个observable sequences。相似的，你也不需要自己实现IObserver<T>接口来监听一个observable集合。你可以使用提供了许多静态LINQ操作的Observable类型来创建包含0个，1个或者多个元素的简单集合。另外，Rx提供各种Subscribe扩展方法，它们可以接收OnNext, OnError 和OnCompleted的处理函数作为参数，来代替委托。
下面的例子使用Observable类型的Range操作来创建一个简单的数字集合。监听者通过Observable类型的Subscribe方法来注册监听集合，并提供委托类型的actions来handle OnNext, OnError 和 OnCompleted。
Range操作有多个重载版本。在这里例子中，它创建一个整数序列，从x开始依次到y。
一旦一个订阅发生，值就会被推送到监听者那里。
IObservable<int> source = Observable.Range(1, 10);
IDisposable subscription = source.Subscribe(
x => Console.WriteLine("OnNext: {0}", x),
                		ex => Console.WriteLine("OnError: {0}", ex.Message),
                		() => Console.WriteLine("OnCompleted"));
Console.WriteLine("Press ENTER to unsubscribe...");
Console.ReadLine();
subscription.Dispose();
When an observer subscribes to an observable sequence, the thread calling the Subscribe method can be different from the thread in which the sequence runs till completion. Therefore, the Subscribe call is asynchronous in that the caller is not blocked until the observation of the sequence completes. This will be covered in more details in the Using Schedulers topic.
Subscribe方法返回一个IDisposable对象，它允许你在完成之后清理订阅。通过调用这个对象的Dispose方法来解除订阅并且不会再收到通知。通常不需要显式地取消订阅，除非你想要早点停止监听，或者你的数据源observable sequence拥有比监听者更长的生命周期。在Rx中，Subscriptions被设计为fire-and-forget的形式，而不需要使用finalizer。当IDisposable实例被垃圾收集器收集后，Rx不会自动销毁订阅。然而，Observable操作的默认行为是尽可能快的销毁订阅（也就是当一个 OnCompleted或者OnError消息被发出的时候）。比如，var x = Observable.Zip(a, b).Subscribe();会把x同时监听a和b集合。当a扔出一个错误时，x也会立刻从b上取消订阅。
 
调整一下示例，使用Observer类型的Create方法，可以创建和返回一个指定了特定的OnNext, OnError, 和OnCompleted委托的监听者。然后可以把它传递给Observable类型的Subscribe方法。
IObservable<int> source = Observable.Range(1, 10);
IObserver<int> obsvr = Observer.Create<int>(
                    x => Console.WriteLine("OnNext: {0}", x),
                    ex => Console.WriteLine("OnError: {0}", ex.Message),
                    () => Console.WriteLine("OnCompleted"));
IDisposable subscription = source.Subscribe(obsvr);
Console.WriteLine("Press ENTER to unsubscribe...");
Console.ReadLine();
subscription.Dispose();
除了通过scratch创建一个observable sequence，也可以把现有的迭代器（enumerators），.NET事件和异步模型转换成一个observable sequence。

Using a timer
以下示例使用Timer操作创建一个集合。这个集合会在5秒过后把第一个值推送出去，然后每隔1秒推送下一个值。为例方便示例，我们在每个元素被推送出去的时候链接上了时间戳Timestamp。
Console.WriteLine("Current Time: " + DateTime.Now);
var source = Observable.Timer(TimeSpan.FromSeconds(5), TimeSpan.FromSeconds(1)).Timestamp();
using (source.Subscribe(x => Console.WriteLine("{0}: {1}", x.Value, x.Timestamp)))
      {
           Console.WriteLine("Press any key to unsubscribe");
           Console.ReadKey();
      }
Console.WriteLine("Press any key to exit");
Console.ReadKey();

Converting an Enumerable Collection to an Observable Sequence
通过ToObservable操作，你可以把一个普通的enumerable集合转换成一个observable sequence，并监听它。
IEnumerable<int> e = new List<int> { 1, 2, 3, 4, 5 };
IObservable<int> source = e.ToObservable();
IDisposable subscription = source.Subscribe(
                           x => Console.WriteLine("OnNext: {0}", x),
                           ex => Console.WriteLine("OnError: {0}", ex.Message),
                           () => Console.WriteLine("OnCompleted"));
Console.ReadKey();
 
Cold vs. Hot Observables
Cold observables start running upon subscription, i.e., the observable sequence only starts pushing values to the observers when Subscribe is called. Values are also not shared among subscribers. This is different from hot observables such as mouse move events or stock tickers which are already producing values even before a subscription is active. When an observer subscribes to a hot observable sequence, it will get the current value in the stream. The hot observable sequence is shared among all subscribers, and each subscriber is pushed the next value in the sequence. For example, even if no one has subscribed to a particular stock ticker, the ticker will continue to update its value based on market movement. When a subscriber registers interest in this ticker, it will automatically get the latest tick.
The following example demonstrates a cold observable sequence. In this example, we use the Interval operator to create a simple observable sequence of numbers pumped out at specific intervals, in this case, every 1 second.
Two observers then subscribe to this sequence and print out its values. You will notice that the sequence is reset for each subscriber, in which the second subscription will restart the sequence from the first value.

IObservable<long> source = Observable.Interval(TimeSpan.FromSeconds(1));
IDisposable subscription1 = source.Subscribe(
x => Console.WriteLine("Observer 1: OnNext: {0}", x),
ex => Console.WriteLine("Observer 1: OnError: {0}", ex.Message),
() => Console.WriteLine("Observer 1: OnCompleted"));
IDisposable subscription2 = source.Subscribe(
x => Console.WriteLine("Observer 2: OnNext: {0}", x),
ex => Console.WriteLine("Observer 2: OnError: {0}", ex.Message),
() => Console.WriteLine("Observer 2: OnCompleted"));
Console.WriteLine("Press any key to unsubscribe");
Console.ReadLine();
subscription1.Dispose();
subscription2.Dispose();

 
In the following example, we convert the previous cold observable sequence source to a hot one using the Publish operator, which returns an IConnectableObservable instance we name hot. The Publish operator provides a mechanism to share subscriptions by broadcasting a single subscription to multiple subscribers. hot acts as a proxy and subscribes to source, then as it receives values from source, pushes them to its own subscribers. To establish a subscription to the backing source and start receiving values, we use the IConnectableObservable.Connect() method. Since IConnectableObservable inherits IObservable, we can use Subscribe to subscribe to this hot sequence even before it starts running. Notice that in the example, the hot sequence has not been started when subscription1 subscribes to it. Therefore, no value is pushed to the subscriber. After calling Connect, values are then pushed to subscription1. After a delay of 3 seconds, subscription2 subscribes to hot and starts receiving the values immediately from the current position (3 in this case) until the end. The output looks like this:

Console.WriteLine("Current Time: " + DateTime.Now);

//creates a sequence
var source = Observable.Interval(TimeSpan.FromSeconds(1));
            
// convert the sequence into a hot sequence
IConnectableObservable<long> hot = Observable.Publish<long>(source);  

// no value is pushed to 1st subscription at this point
IDisposable subscription1 = hot.Subscribe(                        
x => Console.WriteLine("Observer 1: OnNext: {0}", x),
ex => Console.WriteLine("Observer 1: OnError: {0}", ex.Message),
() => Console.WriteLine("Observer 1: OnCompleted"));
Console.WriteLine("Current Time after 1st subscription: " + DateTime.Now);
Thread.Sleep(3000);  //idle for 3 seconds
hot.Connect();       // hot is connected to source and starts pushing value to subscribers
Console.WriteLine("Current Time after Connect: " + DateTime.Now);
Thread.Sleep(3000);  //idle for 3 seconds
Console.WriteLine("Current Time just before 2nd subscription: " + DateTime.Now);

// value will immediately be pushed to 2nd subscription
IDisposable subscription2 = hot.Subscribe(     
x => Console.WriteLine("Observer 2: OnNext: {0}", x),
ex => Console.WriteLine("Observer 2: OnError: {0}", ex.Message),
() => Console.WriteLine("Observer 2: OnCompleted"));
Console.ReadKey();
 
Bridging with Existing .NET Events
Rx提供了工厂方法来桥接现有的.NET异步资源，这样你可以在任何形式的数据流上使用Rx提供的丰富的组合，过滤和资源管理特性。这个主题介绍了FromEventPattern操作，它允许你把一个.NET事件“输入”到Rx变成一个observable sequence。每一次事件触发的时候，一个OnNext消息就会被提交给observable sequence。然后你像任何其他observable sequence一样操作事件数据。
Rx的目的不在于替换现有的异步编程模型比如.NET事件（Task Parallel Library的异步模型）。然而，当你试图组合事件，Rx的工厂方法可以给你提供当前编程模型无法提供的便利。这在资源管理（比如，取消订阅）和过滤（比如，选择接收什么样的数据）上尤其明显。

Converting a .NET event to a Rx Observable Sequence
以下示例创建一个简单的.NET鼠标移动事件的事件处理函数，然后打印鼠标位置。
var lbl = new Label();
var frm = new Form { Controls = { lbl } };
frm.MouseMove += (sender, args) =>
{
lbl.Text = args.Location.ToString();
};
Application.Run(frm);
要把事件引入到Rx中，可以使用FromEventPattern操作，并且提供将会被触发的事件所提供的EventArgs对象。FromEventPattern操作作用在那些接收一个sender对象和一个SomeEventArgs参数的事件上，并使用反射来帮你找到add/remove方法。然后把给定的事件转换成一个EventPattern<SomeEventArgs>类型的observable sequence，他会捕捉sender以及事件参数（SomeEventArgs）。
对于那些只有一个参数的委托（非标准的事件），你可以使用FromEvent操作，它需要一对方法作为参数，用来attach和detach处理函数。
以下的示例中，把一个Windows Form的鼠标移动事件流转换成一个observable sequence。每一次鼠标移动事件触发的时候，监听者都会受到一个OnNext通知。我们可以从通知中的参数EventArgs来获取鼠标移动的位置。
IObservable<EventPattern<MouseEventArgs>> move = Observable.FromEventPattern<MouseEventArgs>(frm, "MouseMove");
move.Subscribe(evt =>
{
lbl.Text = evt.EventArgs.Location.ToString();
});

Notice that in this sample, move becomes an observable sequence in which we can manipulate further. The Querying Observable Sequences using LINQ Operators topic will show you how you can project this sequence into a collection of Points type and filter its content, so that your application will only receive values that satisfy a certain criteria.
Cleaning up of the event handler is taken care of by the IDisposable object returned by the Subscribe method. Calling Dispose (done by reaching the end of the using-block in this example) will release all resources being used by the sequence including the underlying event handler. This essentially takes care of unsubscribing to an event on your behalf.
 
Bridging with Existing Asynchronous Sources
Besides .NET events, other asynchronous data sources exist in the .NET Framework. One of them is the asynchronous method pattern. In this design pattern, two methods are provided. One method (usually named BeginX) is used to start the computation and returns an IAsyncResult handle that’s passed to the second method (usually named EndX), which then retrieves the result of the computation. Completion is usually signaled by implementing an AsyncCallback delegate or polling IAsyncResult.IsCompleted. Code adhere to this pattern is often difficult to read and maintain. In this topic, we will show how to use Rx factory methods to convert such asynchronous data sources to observable sequences.
Converting Async Patterns to Observable Sequences
Many asynchronous methods in .NET are written with signatures like BeginX and EndX where X is the method name that is being executed asynchronously. BeginX takes arguments to execute the method, an AsyncCallback which is an action that takes an IAsyncResult and returns nothing, and finally an object state. EndX takes the IAsyncResult which is passed in from the AsyncCallback to retrieve the value of the asynchronous call.
The FromAsyncPattern operator of the Observable type wraps the Begin and End methods (which are being passed as parameters to the operator), and returns a function that takes the same parameters as Begin and returns an observable. This observable represents a sequence that publishes a single value, which is the asynchronous result of the call you just specified.
In the following example, we will convert BeginRead and EndRead for a Stream object which uses the IAsyncResult pattern to a function that returns an observable sequence. For the generic parameters of the FromAsyncPattern operator, we specify the types of the arguments of BeginRead up to the callback. Since the EndRead method returns a value, we append this type as the final generic parameter for FromAsyncPattern. If you hover over var for read, you will notice that the return value of FromAsyncPattern is a function delegate that has the following signature:  Func<byte[], int32,int32, IObservable<int32>>, which means that this function takes 3 parameters (the same ones for BeginRead) and returns an IObservable<Int32>. This IObservable contains one value, which is the integer returned by EndRead, and contains the number of bytes read from the stream, between zero (0) and the number of bytes you requested. Since we now get an IObservable instead of an IAsyncResult, we can use all the LINQ operators available to Observables and subscribe, parse or compose it.

Stream inputStream = Console.OpenStandardInput();
var read = Observable.FromAsyncPattern<byte[], int, int, int>(inputStream.BeginRead, inputStream.EndRead);
byte[] someBytes = new byte[10];
IObservable<int> source = read(someBytes, 0, 10);
IDisposable subscription = source.Subscribe(
x => Console.WriteLine("OnNext: {0}", x),
ex => Console.WriteLine("OnError: {0}", ex.Message),
() => Console.WriteLine("OnCompleted"));
Console.ReadKey();
 
Querying Observable Sequences using LINQ Operators
In Bridging with Existing .NET Events, we have converted existing .NET events into observable sequences to subscribe to them. In this topic, we will look at the first-class nature of observable sequences as IObservable<T> objects, in which generic LINQ operators are supplied by the Rx assemblies to manipulate these objects. Most operators take an observable sequence and perform some logic on it and output another observable sequence. In addition, as you can see from our code samples, you can even chain multiple operators on a source sequence to tweak the resulting sequence to your exact requirement.
Using Different Operators
We have already used the Create and Generate operators in previous topics to create and return simple sequences. We have also used the FromEventPattern operator to convert existing .NET events into observable sequences. In this topic, we will use other static LINQ operators of the Observable type so that you can filter, group and transform data. Such operators take observable sequence(s) as input, and produce observable sequence(s) as output.
Combining different sequences
把多个observable序列组合成单个observable序列。注意，在组合序列的时候数据不会被转换。
Contact操作
以下示例使用Contact操作来把两个序列组合成单个序列并监听它。
var source1 = Observable.Range(1, 3);
var source2 = Observable.Range(1, 3);
source1.Concat(source2).Subscribe(Console.WriteLine);
Console.ReadLine();
组合后的结果序列是1，2，3，1，2，3。这是因为第二个序列（source2）不会被激活，直到第一个序列（source1）所有的值被推送出去之后才会被激活。只有在source1完成之后source2才会开始把值推送到结果序列。然后监听者会从结果序列中得到所有的值。
Merge操作
与Merge操作相比，如果使用以下的代码，你会得到1，1，2，2，3，3，4，5。这是因为两个序列是被同时激活的，值会根据他们在数据源中的顺序被推送。结果序列会在最后一个数据源序列推送完所有的值后完成。
var source1 = Observable.Range(1, 5);
var source2 = Observable.Range(1, 3);
source1.Merge(source2).Subscribe(Console.WriteLine);
Console.ReadLine();
Notice that for Merge to work, all the source observable sequences need to be of the same type of IObservable<T>. The resultant sequence will be of the type IObservable<T>. If source1 produces an OnError in the middle of the sequence, then the resultant sequence will complete immediately. 
Catch操作
如果第一个数据源序列完成推送后没有任何错误被抛出，则不会推送第二个序列。
var source1 = Observable.Range(1, 3);
var source2 = Observable.Range(4, 3);
source1.Catch(source2).Subscribe(Console.WriteLine);
Console.ReadLine();
结果：1，2，3

OnErrorResumeNext操作
OnErrorResumeNext始终会继续推送第二个数据序列，即使第一个数据序列因为某个错误而没有完成。以下示例中，尽管source1表示一个因为异常而被终结的序列（通过使用Throw操作），监听者依然会收到source2推送的值。所以如果你的序列可能会产生错误的话，使用OnErrorResumeNext可以保证你的监听者能接收到其他的一些值。
var source1 = Observable.Throw<int>(new Exception("An error has occurred."));
var source2 = Observable.Range(4, 3);
source1.OnErrorResumeNext(source2).Subscribe(Console.WriteLine);
Console.ReadLine();
结果：4，5，6


Notice that for all these combination operators to work, all the observable sequences need to be of the same type of T.

 
Projection
Select操作可以把一个observable序列中的所有元素转换成另一种形式。
以下例子中，我们把一个整数序列转换成一个相应的字符串。
var seqNum = Observable.Range(1, 5);
var seqString = from n in seqNum
    select new string('*', (int)n);
seqString.Subscribe(str => { Console.WriteLine(str); });
Console.ReadKey();

以下例子将一个.NET事件转换成observable序列，使用Select操作把IEventPattern<MouseEventArgs>数据类型project（转换？）成Point类型。这种情况下，我们把鼠标移动事件序列转换成一种可以在将来操作和转化的数据类型。
var frm = new Form();
IObservable<EventPattern<MouseEventArgs>> move = Observable.FromEventPattern<MouseEventArgs>(frm, "MouseMove");
IObservable<System.Drawing.Point> points = 	from evt in move
       	select evt.EventArgs.Location;
points.Subscribe(pos => Console.WriteLine("mouse at " + pos));
Application.Run(frm);

SelectMany操作
SelectMany操作有多个重载版本，其中一个以一个选择器函数作为参数。这个选择器函数会在每个observable源序列推送出来的值上被调用。选择器函数把每个值都转换成一个迷你observable序列。最后SelectMany操作把所有的迷你序列整合成单个结果序列，然后结果序列会被推送给监听者。
SelectMany返回的observable会在源序列以及选择器函数产生的所有迷你序列完成的时候触发OnCompleted通知。会在源数据流产生一个错误或者选择器函数产生一个异常或者任何一个迷你序列产生错误的时候触发OnError通知。
以下例子首先创建了一个每隔5秒产生一个整数的数据源序列，然后只取前两个值（通过Take操作）。然后使用SelectMany操作来把每个整数用另一个序列{100, 101, 102}来取代。这样就产生了两个迷你observable序列：{100, 101, 102}和{100, 101, 102}。他们最终被整合成单个整数流{100, 101, 102, 100, 101, 102} 并被推送给监听者。
var source1 = Observable.Interval(TimeSpan.FromSeconds(5)).Take(2);
var proj = Observable.Range(100, 3);
var resultSeq = source1.SelectMany(proj);

var sub = resultSeq.Subscribe(x => Console.WriteLine("OnNext : {0}", x.ToString()),
ex => Console.WriteLine("Error : {0}", ex.ToString()),
() => Console.WriteLine("Completed"));
 
Filtering
Generate操作
以下示例中，使用Generate操作来创建一个简单的数字observable序列。Generate有多个重载版本。这个例子中，它带一个初始状态（这个例子中是0），一个用于中止的条件函数（这个例子中是少于10次），一个迭代器（这个例子中是+1），一个结果选择器（这个例子中是当前值的平方函数），然后使用Where和Select操作来输出那些小于15的值。
IObservable<int> seq = Observable.Generate(0, i => i < 10, i => i + 1, i => i * i);
IObservable<int> source = 	from n in seq
where n < 15
select n;
source.Subscribe(x => { Console.WriteLine(x); });   // output is 0, 1, 4，9
Console.ReadKey();

以下示例是之前的一个示例的扩展，之前的示例使用Select操作把IEventPattern<MouseEventArgs>数据类型转换成Point类型。在以下示例中，我们使用Where和Select操作来提取那些我们感兴趣的鼠标移动。在这个例子中，我们过滤出来那些在二等分线上的鼠标移动（鼠标指针X=Y）。
var frm = new Form();
IObservable<EventPattern<MouseEventArgs>> move = Observable.FromEventPattern<MouseEventArgs>(frm, "MouseMove");
IObservable<System.Drawing.Point> points = 	from evt in move
select evt.EventArgs.Location;
var overfirstbisector = from pos in points
  where pos.X == pos.Y
  select pos;
var movesub = overfirstbisector.Subscribe(pos => Console.WriteLine("mouse at " + pos));


 
Time-based Operation
使用Buffer操作来执行基于时间的操作。
缓冲一个observable序列意味着一个observable序列的值被放入一个基于特定时间间隔或者计数总数的缓冲器。这在当一个序列推送巨大数量的数据，而监听者没有资源处理这些值的时候特别有用。通过根据时间或者计数来把值缓冲起来，并且只在条件满足（或者源序列完成）的时候返回结果，监听者就可以在自己的步调上进行OnNext调用。
以下示例中，先创建一个每隔一秒产生一个整数的简单序列。然后使用Buffer操作指定每个缓冲器持有源序列的前5个项目。当缓冲器满的时候会调用OnNext。然后我们使用Sum操作来计算缓冲器中的值的和。缓冲器会自动被重置并开始另一次循环。输出结果将会是10，35，60。。。。也就是0+1+2+3+4=10，5+6+7+8+9=35，依次类推。
var seq = Observable.Interval(TimeSpan.FromSeconds(1));
var bufSeq = seq.Buffer(5);
bufSeq.Subscribe(values => Console.WriteLine(values.Sum()));

我们也可以创建一个指定特定时间间隔的缓冲器。以下示例中，缓冲器会持有3秒内源序列推送的项目。输出结果是3，12，21。。。。即0+1+2=3，3+4+5=12，依次类推。
var seq = Observable.Interval(TimeSpan.FromSeconds(1));
var bufSeq = seq.Buffer(TimeSpan.FromSeconds(3));
bufSeq.Subscribe(value => Console.WriteLine(value.Sum()));

 
Using Subjects
Subject<T>类型同时继承了IObservable<T>和IObserver<T>，也就意味着它既是一个observer也是一个observable。你可以使用一个subject来注册所有的监听者（observers），然后把这个subject注册到一个后台数据源。这样，这个subject就可以作为一个注册者的集合和一个源的代理（the subject can act as a proxy for a group of subscribers and a source）。你可以使用subjects来实现自定义的缓存，缓冲和时间位移的observable。另外，你可以使用subjects来广播数据给多个subscribers。
subjects默认不会在线程之间执行任何同步操作。他们不带一个scheduler，而是假设所有的连续性（serialization）和语法正确性（grammatical correctness）都已经被subject的调用者处理。A subject simply broadcasts to all subscribed observers in the thread-safe list of subscribers。这样做可以减少管理的消耗和提高性能。If, however, you want to synchronize outgoing calls to observers using a scheduler, you can use the Synchronize method to do so.
以下示例中，我们创建一个subject，注册到这个subject然后使用同一个subject来推送值给监听者。这样做，我们就把推送（publication）和注册（subscription）整合到了相同的源头。
另外，为了接收一个IObserver<T>，Subscribe方法还有一个重载版本，它带一个Action<T>作为OnNext，这意味着这个action会在每个值被推送的时候执行。在我们的例子中，任何时候OnNext被调用，值就会被写到控制台。
Subject<int> subject = new Subject<int>();
var subscription = subject.Subscribe(x => Console.WriteLine("Value published: {0}", x),
() => Console.WriteLine("Sequence Completed."));
subject.OnNext(1);
subject.OnNext(2);

Console.WriteLine("Press any key to continue");
Console.ReadKey();
subject.OnCompleted();
subscription.Dispose();

以下示例说明了Subject的代理和广播特性。我们先创建一个每秒产生一个整数的源序列。然后创建一个Subject，把他作为一个监听者传递给源，这样它就会收到源序列推送出来的所有值。之后，我们再创建两个以这个subject作为源的监听（subscriptions）。
然后subSubject1 和subSubject2 监听会收到任何（从源头）推送到Subject的值。

var source = Observable.Interval(TimeSpan.FromSeconds(1));
Subject<long> subject = new Subject<long>();
var subSource = source.Subscribe(subject);
var subSubject1 = subject.Subscribe(
x => Console.WriteLine("Value published to observer #1: {0}", x),
() => Console.WriteLine("Sequence Completed."));
var subSubject2 = subject.Subscribe(
x => Console.WriteLine("Value published to observer #2: {0}", x),
() => Console.WriteLine("Sequence Completed."));
Console.WriteLine("Press any key to continue");
Console.ReadKey();
subject.OnCompleted();
subSubject1.Dispose();
subSubject2.Dispose();

Different types of Subjects
The Subject<T> type in the Rx library is a basic implementation of the ISubject<T> interface (you can also implement the ISubject<T> interface to create your own subject types). There are other implementations of ISubject<T> that offer different functionalities. All of these types store some (or all of) values pushed to them via OnNext, and broadcast it back to its observers. In this way, they convert a Hot Observable into a Cold one. This means that if you Subscribe to any of these more than once (i.e. Subscribe -> Unsubscribe -> Subscribe again), you will see at least one of the same value again. For more information on hot and cold observables, see the last section of the Creating and Subscribing to Simple Observable Sequences topic.
ReplaySubject stores all the values that it has published. Therefore, when you subscribe to it, you automatically receive an entire history of values that it has published, even though your subscription might have come in after certain values have been pushed out. BehaviourSubject is similar to ReplaySubject, except that it only stored the last value it published. BehaviourSubject also requires a default value of type T upon initialization. This value is sent to observers when no other value has been received by the subject yet. This means that all subscribers will receive a value instantly on Subscribe, unless the Subject has already completed. AsyncSubject is similar to the Replay and Behavior subjects, however it will only store the last value, and only publish it when the sequence is completed. You can use the AsyncSubject type for situations when the source observable is hot and might complete before any observer can subscribe to it. In this case, AsyncSubject can still provide the last value and publish it to any future subscribers.
 
Using Schedulers
A scheduler controls when a subscription starts and when notifications are published. It consists of three components. It is first a data structure. When you schedule for tasks to be completed, they are put into the scheduler for queueing based on priority or other criteria. It also offers an execution context which denotes where the task is executed (e.g., in the thread pool, current thread, or in another app domain). Lastly, it has a clock which provides a notion of time for itself (by accessing the Now property of a scheduler). Tasks being scheduled on a particular scheduler will adhere to the time denoted by that clock only.
Schedulers also introduce the notion of virtual time (denoted by the VirtualScheduler type), which does not correlate with real time that is used in our daily life. For example, a sequence that is specified to take 100 years to complete can be scheduled to complete in virtual time in a mere 5 minutes. This will be covered in the Testing and Debugging Observable Sequences topic.
Scheduler Types
The various Scheduler types provided by Rx all implement the IScheduler interface. Each of these can be created and returned by using static properties of the Scheduler type. The ImmediateScheduler (by accessing the static Immediate property) will start the specified action immediately. The CurrentThreadScheduler (by accessing the static CurrentThread property) will schedule actions to be performed on the thread that makes the original call. The action is not executed immediately, but is placed in a queue and only executed after the current action is complete. The DispatcherScheduler(by accessing the static Dispatcher property) wills schedule actions on the current Dispatcher, which is beneficial to Silverlight developers who use Rx. Specified actions are then delegated to the Dispatcher.BeginInvoke() method in Silverlight. NewThreadScheduler (by accessing the static NewThreadproperty) schedules actions on a new thread, and is optimal for scheduling long running or blocking actions. TaskPoolScheduler (by accessing the static TaskPool property) schedules actions on a specific Task Factory. ThreadPoolScheduler (by accessing the static ThreadPool property) schedules actions on the thread pool. Both pool schedulers are optimized for short-running actions.
Using Schedulers
You may have already used schedulers in your Rx code without explicitly stating the type of schedulers to be used. This is because all Observable operators that deal with concurrency have multiple overloads. If you do not use the overload which takes a scheduler as an argument, Rx will pick a default scheduler by using the principle of least concurrency. This means that the scheduler which introduces the least amount of concurrency that satisfies the needs of the operator is chosen.  For example, for operators returning an observable with a finite and small number of messages, Rx calls Immediate.  For operators returning a potentially large or infinite number of messages, CurrentThread is called. For operators which use timers, ThreadPool is used.
Because Rx uses the least concurrency scheduler, you can pick a different scheduler if you want to introduce concurrency for performance purpose, or when you have a thread-affinity issue.  An example of the former is that when you do not want to block a particular thread, in this case, you should use ThreadPool.  An example of the latter is that when you want a timer to run on the UI, in this case, you should use Dispatcher. To specify a particular scheduler, you can use those operator overloads that take a scheduler, e.g., Timer(TimeSpan.FromSeconds(10), Scheduler.DispatcherScheduler()).
In the following example, the source observable sequence is producing values at a frantic pace. The default overload of the Timer operator would place OnNext messages on the ThreadPool.

Observable.Timer(Timespan.FromSeconds(0.01))
          .Subscribe(…);

This will queue up on the observer quickly. We can improve this code by using the ObserveOn operator, which allows you to specify the context that you want to use to send pushed notifications (OnNext) to observers. By default, the ObserveOn operator ensures that OnNext will be called as many times as possible on the current thread. You can use its overloads and redirect the OnNext outputs to a different context. In addition, you can use the SubscribeOn operator to return a proxy observable that delegates actions to a specific scheduler. For example, for a UI-intensive application, you can delegate all background operations to be performed on a scheduler running in the background by using SubscribeOn and passing to it a ThreadPoolScheduler. To receive notifications being pushed out and access any UI element, you can pass an instance of the DispatcherScheduler to the ObserveOn operator.
The following example will schedule any OnNext notifications on the current Dispatcher, so that any value pushed out is sent on the UI thread. This is especially beneficial to Silverlight developers who use Rx.

Observable.Timer(Timespan.FromSeconds(0.01))
          .ObserveOn(Scheduler.DispatcherScheduler)
          .Subscribe(…);

Instead of using the ObserveOn operator to change the execution context on which the observable sequence produces messages, we can create concurrency in the right place to begin with. As operators parameterize introduction of concurrency by providing a scheduler argument overload, passing the right scheduler will lead to fewer places where the ObserveOn operator has to be used. For example, we can unblock the observer and subscribe to the UI thread directly by changing the scheduler used by the source, as in the following example. In this code, by using the Timer overload which takes a scheduler, and providing the Scheduler.Dispatcher instance, all values pushed out from this observable sequence will originate on the UI thread.

Observable.Timer(Timespan.FromSeconds(0.01), Scheduler.DispatcherScheduler)
          .Subscribe(…);

You should also note that by using the ObserveOn operator, an action is scheduled for each message that comes through the original observable sequence. This potentially changes timing information as well as puts additional stress on the system. If you have a query that composes various observable sequences running on many different execution contexts, and you are doing filtering in the query, it is best to place ObserveOn later in the query. This is because a query will potentially filter out a lot of messages, and placing the ObserveOn operator earlier in the query would do extra work on messages that would be filtered out anyway. Calling the ObserveOn operator at the end of the query will create the least performance impact.
Another advantage of specifying a scheduler type explicitly is that you can introduce concurrency for performance purpose, as illustrated by the following code.

seq.GroupBy(...)
        .Select(x=>x.ObserveOn(Scheduler.NewThread))
        .Select(x=>expensive(x))  // perform operations that are expensive on resources
 
public static class ViewModelExtension
{
private static string GetPropertyName<T>(INotifyPropertyChanged model, Expression<Func<T>> func)
{
var expression = func.Body as MemberExpression;
return expression.Member.Name;
}

private static IObservable<PropertyChangedEventArgs> GetPropertyObserver(INotifyPropertyChanged model, string propertyName)
{
return Observable.FromEventPattern<PropertyChangedEventHandler, PropertyChangedEventArgs>(
h => model.PropertyChanged += h,
h => model.PropertyChanged -= h)
.Where(x => x.EventArgs.PropertyName == propertyName)
.Select(x => x.EventArgs);
}

public static IObservable<PropertyChangedEventArgs> GetPropertyObserver<T>(this INotifyPropertyChanged model, Expression<Func<T>> func)
{
string propertyName = GetPropertyName(model, func);
return GetPropertyObserver(model, propertyName);
}
}
 
Simple factory methods
•	Observable.Return
接收一个T类型的值，返回一个单值Observable序列，然后完成。
singleValue = Observable.Return<string>("Value");
//Can be reduced to the following
singleValue = Observable.Return("Value");

•	Observable.Empty
返回一个空Observable，即：仅推送一个完成OnCompleted 通知。
var empty = Observable.Empty<string>();

•	Observable.Never
返回一个无限序列，没有任何通知。
var never = Observable.Never<string>();

•	Observable.Throw
创建一个仅有一个错误OnError 通知的序列，包含传递给方法的异常。
var throws = Observable.Throw<string>(new Exception()); 

 
•	Observable.Create
本质上，这个方法允许你指定一个委托，它会在任何时候发生一个监听的时候被执行。组成监听的IObserver<T>会被传递你的委托，因此你可以在需要的时候调用OnNext/OnError/OnCompleted方法。这是你需要关心IObserver<T>接口的少数情况之一。
Create工厂方法是实现自定义Observable序列的推荐方式。Subjects的使用应该最大程度停留在示例和测试。Subjects虽然简化了Rx的使用，然而它们暴露一些Create方法消除的令人担忧的事情。RX实际上是一种功能编程范式。使用Subjects意味着我们在管理状态，而状态潜在的是变化的。变化的状态和异步编程很难做到正确。另外，许多操作符（扩展方法）都已经谨慎编写来确保监听和序列的生命周期被正确的和一致性的维护。当引入Subjects的时候，可能会破坏这一点。如果显式地使用Subjects，在将来的releases可能还会看到巨大的性能降级。
Create工厂方法同样也是创建自定义的实现IObservable接口的类型的推荐方式。自己实现observer/observable接口完全没有必要。Rx解决了一些你可能没有考虑到的错综复杂的事情，比如监听和通知的线程安全。
使用Create方法而不是Subjects的一个巨大好处是，序列将会被延迟计算（评估）。延迟计算是Rx的一个重要部分。它给一些其他的强大特性打开了一扇门，比如调度和组合序列。委托只会在发生一个监听的时候被调用。
 
SubscribeOn and ObserveOn
在RX中，通常有两件事你希望用来控制并发：
1.	监听的调用
2.	通知的观察
通过IObservable<T>两个扩展方法SubscribeOn和ObserveOn暴露。他们都有一个重载版本，接收一个IScheduler (或 SynchronizationContext) 并返回一个IObservable<T>。
SubscribeOn方法用来描述你想要任何的warm-up和后台处理代码如何被调度。比如，如果你在Observable.Create使用SubscribeOn，那么传递给Create方法的委托将会在指定的调度器上运行。
ObserveOn 方法用来描述在哪里调度通知。
即：
SubscribeOn – 在哪个线程上处理并产生通知。（OnNext）
ObserveOn  –  在哪个线程上接收并发送通知。（比如在UI线程上显示通知）
