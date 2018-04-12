Threads and Threading

操作系统使用进程processes来分隔正在执行的不同的应用程序。线程Threads是操作系统分配处理器时间的基本单元，在进程中有多个线程可以执行代码。每个线程维护异常处理函数，一个调度优先级，以及一组系统用来保存线程上下文直到它被调度的结构。线程上下文包含了线程所用来无缝恢复执行所需的所有信息，包括线程的CPU注册和堆栈，在线程宿主进程中的位置空间。
.NET框架进一步分割操作系统的进程成轻量的受管理的子进程，称为应用程序域，由System.AppDomain表示。 在同一个受管理的进程中，一个或者多个受管理的线程（由System.Threading.Thread表示）可以运行在一个或者任意数量的应用程序域中。尽管每个应用程序域从单个线程开始，这个应用程序域中的代码可以创建额外的应用程序域和额外的线程。带来的结果是，在同一个受管理的进程中，一个受管理的线程可以在应用程序域之间自由的移动；你有可能仅仅只有一个线程在多个应用程序域之间移动。
操作系统支持多个进程的多个线程同时执行。这是通过在线程之间分隔可用的处理器时间来实现，一个接一个地给线程分配处理器时间薄片（slice）。当 - 当前执行的线程 - 的时间薄片消逝的时候，线程被挂起（暂停），另一个线程恢复运行。当系统从一个线程切换到另一个线程时，它保存被抢占（即挂起）的线程的上下文，并重新载入保存的 线程队列中下一个线程的线程上下文。
时间薄片的长度基于操作系统和处理器。由于每个时间薄片都很小，所以多个线程似乎在同一时间执行，即使只有仅仅一个处理器。这就是多个处理器系统在可用的处理器上分配可执行的线程的真实情况。





 
Parallel Programming in .NET
Data Parallelism (Task Parallel Library)

Data Parallelism（数据平行）指的是在一个数组或者集合的元素上同时执行相同的操作。在数据平行操作中，集合源被分块，使得多个线程可以同时操作不同的块。
Task Parallel Library (TPL) 通过System.Threading.Tasks.Parallel类来支持数据平行。这个类提供了for和foreach循环的基于方法的平行实现。使用 Parallel.For 和Parallel.ForEach。你不需要创建线程或者排列工作项。在基础的循环中，你不需要使用锁。TPL负责所有的底层工作。
// Sequential version            
foreach (var item in sourceCollection)
{
    Process(item);
}

// Parallel equivalent
Parallel.ForEach(sourceCollection, item => Process(item));

当一个平行循环运行的时候，TPL把数据源分块，这样，循环可以在多个部分上同时操作。背后实际上，Task Scheduler（任务调度器）根据系统资源和工作量来分块任务。如果工作量变的不平衡，调度器会适时地在多个线程和处理器之间重新分配工作。
Parallel.For 和Parallel.ForEach方法都有多个重载来允许你终止或者跳出循环操作，在其他线程上监视循环的状态，维护线程本地变量，终结线程本地对象，控制并发深度等等。实现这些功能的帮助类包含ParallelLoopState, ParallelOptions, ParallelLoopResult, CancellationToken 和CancellationTokenSource.




 
Task-based Asynchronous Programming

Task Parallel Library (TPL)基于task（任务）的概念，它代表一个异步操作。在某些方面，一个任务类似于一个线程或者线程池工作项，但是它在更高的抽象层。术语：task parallelism指的是一个或者多个独立的任务同时运行。任务提供了两个主要的好处：
•	更高效和灵活地使用系统资源。
在表象之后，任务被排列到线程池中，线程池通过检查和调整线程的数量作为算法来增强并提供负载平衡来最大化输出。这使得任务相对轻量化，并且你可以创建多个任务来允许细粒度的并行。
•	比线程或者工作项拥有更多的编程性的控制能力。
任务以及围绕他们建立的框架提供了丰富的API的集合，来支持等待，取消，后继，健壮的异常处理，细节化的状态，自定义的调度等等。
Creating and running tasks implicitly
Parallel.Invoke方法提供了一个便捷的方式来同时运行多个随意的声明语句。
Parallel.Invoke(() => DoSomeWork(), () => DoSomeOtherWork());

Note ：在这表象背后，通过Invoke创建的任务实例的数量不是一定（不需要）等于所提供的委托的数量。TPL使用各种优化选项，尤其在使用巨大数量的委托时。

Creating and running tasks explicitly

System.Threading.Tasks.Task类代表没有返回值的任务，System.Threading.Tasks.Task<TResult>类代表有一个返回值的任务，继承自Task。任务对象负责处理基础的细节，并提供在任务对象的生命周期内，可以从调用的线程访问的方法和属性。
A.	通过传递一个封装了 任务将会执行的代码 的委托来创建一个Task。委托可以是一个命名的委托，一个匿名方法，或者是一个lambda表达式。Lambda表达式可以包含对一个命名方法的调用。注意：Task.Wait方法会阻塞当前线程，用来确保任务执行完成。
Task taskA = new Task( () => Console.WriteLine("Hello from taskA."));   
// Start the task.
taskA.Start();

 
B.	通过Task.Run方法来创建并开始一个任务。Run方法使用默认的任务调度器来管理任务，无论当前线程与哪个任务调度器关联。当不需要对任务的创建和调度有更多控制的时候，推荐使用Run方法。
// Define and run the task.
Task taskA = Task.Run( () => Console.WriteLine("Hello from taskA."));

C.	通过TaskFactory.StartNew方法来创建并开始一个任务。当创建和调度不需要分离，并且你需要额外的任务创建选项或者使用一个特定的调度器，或者当你需要通过AsyncState属性来传递额外的状态给任务的时候，使用这个方法。
// Better: Create and start the task in one operation. 
Task taskA = Task.Factory.StartNew(() => Console.WriteLine("Hello from taskA."));

Task和Task<TResult>都各自暴露一个静态的Factory属性，它返回一个TaskFactory类的默认实例。Task<TResult>类有一个Task<TResult>.Result属性，包含任务计算的结果。多个任务异步进行的时候，他们的完成顺序可以是任意的。如果在任务完成之前调用Result属性，则会阻塞调用的线程，直到结果可用。
使用Lambda表达式创建委托，可以访问在当前代码中所有可用的变量。然而在某些情况下，尤其在大部分循环中，它不能如预期的那样捕捉变量。它只能捕捉最终的值，而不是每次跌代后变异的值。
for (int i = 0; i < 10; i++)
{
Task.Factory.StartNew(() =>
{
Console.WriteLine(i);
});
}
// The example displays output like the following:
// 10     
// 10 
    

 
你可以通过Task的构造器提供一个状态对象来访问每次跌代上的值。
for (int i = 0; i < 10; i++)
{
Task.Factory.StartNew((x) =>
{
Console.WriteLine(x);
}, i);
}
// The example displays output like the following:
// 1
// 2   

状态对象作为一个参数传递给任务委托，然后可以通过使用Task.AsyncState属性从Task对象中访问它。

Task Creation Options
var task3 = new Task(() => MyLongRunningMethod(), TaskCreationOptions.LongRunning 
| TaskCreationOptions.PreferFairness);
task3.Start();

var task3 = Task.Factory.StartNew(() => MyLongRunningMethod(),                     TaskCreationOptions.LongRunning | TaskCreationOptions.PreferFairness);

Tasks, threads, and culture
每一个线程都有一个关联的culture和UI culture，分别由Thread.CurrentCulture和Thread.CurrentUICulture属性定义。一个线程的culture用于一些操作，比如格式化，转换，排序和字符串比较等。一个线程的UI culture用于资源查找。通常，除非你通过CultureInfo.DefaultThreadCurrentCulture 和 CultureInfo.DefaultThreadCurrentUICulture属性为所有的线程指定一个默认的culture，否则一个线程的culture会由操作系统的culture来决定。如果你设置一个线程的culture并发起一个新的线程，新线程不会自动继承调用线程的culture，而依然是操作系统的culture。
从.NET 4.6开始，调用线程的culture会被每个任务继承，即使任务异步地运行在一个线程池的线程上。 
Creating task continuations
Task.ContinueWith 和Task<TResult>.ContinueWith方法允许你指定一个在先前任务完成之后执行的任务。先前任务的引用会被传递给后续任务，这样你就可以在后续任务中检查先前任务的状态，以及，通过获取Task<TResult>.Result属性的值，可以使用先前任务的输出作为后继任务的输入。

Creating detached child tasks
当在一个运行中的任务中创建一个新的任务，并且不指定AttachedToParent选项，则新任务不会以任何方法与父任务同步。这种类型的非-同步任务被称为分离嵌套任务或者分离子任务。
var outer = Task.Factory.StartNew(() =>
{
Console.WriteLine("Outer task beginning.");
var child = Task.Factory.StartNew(() =>
{
Thread.SpinWait(5000000);
Console.WriteLine("Detached task completed.");
});
});
outer.Wait();
Console.WriteLine("Outer task completed.");
// The example displays the following output:
// Outer task beginning.
// Outer task completed.
// Detached task completed.

注意：父任务不会等待子任务执行完成。
 
Creating child tasks
当在一个运行中的任务中创建一个新的任务，并且指定AttachedToParent选项，则任务会成为父任务的一个附加子任务。你可以使用AttachedToParent选项来表示结构化的任务并行，因为父任务隐式的等待所有子任务完成。
var parent = Task.Factory.StartNew(() =>
{
Console.WriteLine("Parent task beginning.");
for (int ctr = 0; ctr < 10; ctr++)
{
int taskNo = ctr;
Task.Factory.StartNew((x) =>
{
Thread.SpinWait(5000000);
Console.WriteLine("Attached child #{0} completed.", x);
}, taskNo, TaskCreationOptions.AttachedToParent);
}
});

parent.Wait();
Console.WriteLine("Parent task completed.");
// The example displays output like the following:
// Parent task beginning.
// Attached child #9 completed.
// Attached child #0 completed.
// Attached child #8 completed.
// Parent task completed.

注意：一个父任务可以使用TaskCreationOptions.DenyChildAttach来防止其他任务被附加到父任务。


 
Waiting for tasks to finish
Task和Task<TResult>类提供了多个Task.Wait方法的重载，来允许你等待一个任务完成。另外，多个Task.WaitAll和Task.WaitAny静态方法 的重载允许你等待一组任务中的任何或者所有任务完成。
通常，你会因为以下原因等待任务：
•	主线程依赖于任务的计算结果
•	你必须处理可能从任务中抛出的异常
•	应用程序可能会在所有任务完成执行之前被终结。比如，控制台程序会在Main方法中所有同步代码被执行完之后马上终结。
一些重载允许你制定一个超时时间，另外一些接受一个额外的CancellationToken作为输入参数，因此Wait本身这件事可以被编程性取消或者响应用户输入取消。
当你等待一个任务时，隐式地等待所有他通过TaskCreationOptions.AttachedToParent附加的子任务。如果任务已经完成，则Task.Wait立即返回。任何由任务引起的异常都会通过Task.Wait方法抛出，即使是在任务完成之后调用Task.Wait。

 
Composing tasks
Task.WhenAll
Task.WhenAll方法异步等待多个Task或者Task<TResult>对象完成。它提供了重载版本允许你等待一组不规律的任务。比如，你可以在一个方法调用里等待多个Task或者Task<TResult>对象完成。

Task.WhenAny
Task.WhenAny方法异步等待多个Task或者Task<TResult>对象的其中一个的完成。它提供了重载版本允许你等待一组不规律的任务。它在以下几种情况下特别有用：
•	冗余的操作。考虑一个可以以多种方式被执行的算法或者操作。你可以使用Task.WhenAny方法来选择先完成的操作，然后取消剩余的其他操作。
•	交叉存取的操作。你可以开始必须全部都完成的多个操作，然后使用WhenAny方法在每个操作完成的时候处理结果。在一个操作完成之后，可以开始一个或者多个额外的任务。
•	遏制操作。你可以使用WhenAny方法，通过限制并发操作的数量来扩展之前的例子。
•	过期的操作。你可以使用WhenAny方法在一个或者多个任务和一个在特定时间之后完成的任务之间做选择，比如一个由Delay方法返回的任务。


Task.Delay
在指定的时间之后生成一个Task对象。You can use this method to build loops that occasionally poll for data, introduce time-outs, delay the handling of user input for a predetermined time, and so on.　

Task(T).FromResult
使用Task.FromResult方法，可以创建一个Task<TResult>对象，它持有预先计算的结果。在当你执行一个返回Task<TResult>对象的异步操作，并且Task<TResult>对象的结果之前已经被计算完成的时候有用。
 
Handling exceptions in tasks
当一个任务抛出一个或者多个异常，这些异常被包裹进一个AggregateExceptio异常。这个异常被传播回调用任务的线程，通常是等待任务完成的线程，或者访问Result属性的线程。调用代码可以通过在一个try/catch块中使用任意以下方法来处理异常：
•	Wait方法
•	WaitAll方法
•	WaitAny方法
•	Result属性
调用线程也可以在任务被垃圾收集之前访问它的Exception属性来处理异常。 未处理的异常会在对象被终结的时候触发异常传播行为，从而终结进程，你可以通过访问这个属性来阻止这个行为。

Canceling tasks
许多StartNew和Run方法的重载包含一个CancellationToken参数。

The TaskFactory class
TaskFactory类提供封装了一些通用模式的静态方法用来创建和开始任务以及继续任务。
•	最常用的模式是StartNew，它创建和开始一个任务。
•	当你创建一个有多个祖先的后续任务，使用ContinueWhenAll方法或者ContinueWhenAny方法或者他们在Task<TResult>类中对应的方法。For more information, see Chaining Tasks by Using Continuation Tasks.
•	要封装异步编程模型BeginX和EndX方法到一个Task或者Task<TResult>实例，使用FromAsync方法。For more information, see TPL and Traditional .NET Framework Asynchronous Programming.
The default TaskFactory can be accessed as a static property on the Task class or Task<TResult> class. You can also instantiate a TaskFactory directly and specify various options that include a CancellationToken, a TaskCreationOptions option, a TaskContinuationOptions option, or a TaskScheduler. Whatever options are specified when you create the task factory will be applied to all tasks that it creates, unless the Task is created by using the TaskCreationOptions enumeration, in which case the task's options override those of the task factory.



Tasks without delegates
某些情况，你可能想要使用一个Task封装一些由外部组件而不是你自己的委托所执行的异步操作。如果操作是基于异步编程模型Begin/End模式，你可以使用FromAsync方法。如果不是这种情况，你可以使用TaskCompletionSource<TResult>对象来把操作包裹进一个任务，因此可以获得一些Task编程的好处，比如，支持异常广播和继续。For more information, see TaskCompletionSource<TResult>.

Custom schedulers
大部分程序或者程序集开发者不关心任务运行在哪个处理器上，它如何与其他任务异步化，或者他在线程池System.Threading.ThreadPool上如何调度。他们只要求它尽可能有效的被执行。如果你需要在调度的细节上有更多控制，Task Parallel Library允许你在默认的任务调度器上配置一些设置，设置允许你提供一个自定义的调度器。
 
Chaining Tasks by Using Continuation Tasks

在异步编程中，一个异步操作在完成的时候调用第二个操作并传递数据给它是非常常见的。传统地，这通过回调方法来实现。在TPL中，continuation tasks提供了相同的功能。后继任务是一个由另一个任务在它完成的时候调用的异步任务，即祖先任务。
About continuations
一个后继任务创建于WaitingForActivation 状态。它在祖先任务完成的时候自动激活。在一个后继任务上调用Task.Start会抛出一个System.InvalidOperationException 异常。
后继任务本身是一个任务，并且不会阻塞开始它的线程。调用Task.Wait方法会阻塞线程直到后继任务完成。
Creating a continuation for multiple antecedents
要在所有祖先任务完成时执行一个后继任务，可以调用静态方法Task.WhenAll或者实例方法TaskFactory.ContinueWhenAll。要在任意先祖完成时执行一个后继任务，可以调用静态方法Task.WhenAny或者实例方法TaskFactory.ContinueWhenAny。
注意，调用Task.WhenAll和Task.WhenAny不会阻塞调用的线程。

Continuation options
当你创建一个单-任务的后继，你可以使用ContinueWith重载接收一个System.Threading.Tasks.TaskContinuationOptions枚举值，来指定后继任务开始的条件。比如，你可以指定后继任务只在祖先任务成功完成之后执行，或者完成之后有错误状态的时候执行。如果祖先任务准备调用后继任务的时候条件不满足，则后继任务会直接过渡到TaskStatus.Canceled状态并且之后不能再开始。

 
Passing Data to a Continuation
Task.ContinueWith方法传递一个祖先任务的引用作为参数到后继任务的用户委托。如果祖先任务是一个System.Threading.Tasks.Task<TResult>对象，并且后继任务是在祖先任务完成后开始运行，那么后继任务可以访问任务的Task<TResult>.Result属性。
Task<TResult>.Result属性会阻塞线程直到任务完成。然而如果任务被取消或者失败（faulted），试图访问Result属性会抛出一个AggregateException异常。你可以通过使用OnlyOnRanToCompletion选项来避免这个问题。
如果你想要在祖先任务即使没有完全成功运行完成的时候依旧运行后继任务，你需要警惕异常。一种方式是测试祖先任务的Task.Status属性，并且只在状态不是Faulted或者Canceled时候尝试访问Result属性。你也可以检查祖先任务的Exception属性。

Canceling a Continuation
后继任务的Task.Status属性会在以下情况下被设置为TaskStatus.Canceled：
•	抛出一个OperationCanceledException异常来相应一个取消请求。
•	给后继任务传递的System.Threading.CancellationToken的IsCancellationRequested属性是true。
•	如果因为TaskContinuationOptions参数设置的条件不满足而从未运行。比如一个祖先任务变成TaskStatus.Faulted状态，它的后继任务被传递了一个TaskContinuationOptions.NotOnFaulted选项，那么它不会运行而是会过渡到Canceled状态。
如果一个任务和它的后继表示相同逻辑的操作的两个部分，可以传递同一个cancellationtoken到两个任务。

Continuations and Child Tasks
后继任务直到祖先任务和它所的附加子任务完成之后才会运行。后继任务不会等待分离子任务的完成。注意：Task.Run方法创建一个父任务，它的默认任务创建选项是TaskCreationOptions.DenyChildAttach。用TaskFactory.StartNew方法来创建祖先任务，可以传递TaskCreationOptions.AttachedToParent。
如果子任务与祖先任务是分离的，那么后继任务会在祖先任务一旦完成/终结的时候就运行，而忽略子任务的状态。这个时候，输出结果会根据任务调度器如何处理每个子任务而不同（可能是后继任务先执行，也可能是子任务先执行）。
祖先任务的最终状态依赖于每个附加子任务的最终状态。分离子任务的状态不会影响父任务。
Associating State with Continuations
你可以关联任意状态到一个任务的后继。ContinueWith方法提供重载版本，每个都接收一个Object值代表后继的状态。你可以在之后使用Task.AsyncState属性来访问这个状态对象。如果没有提供一个值，则这个状态对象是null。

Handling Exceptions Thrown from Continuations
一个祖先-后继关系不是一个父-子关系。由后继抛出的异常不会广播到祖先任务。因此，要像处理其他任务的异常一样处理后继任务的异常。
可以使用Wait，WaitAll或者WaitAny方法，或者他的泛型版本，来等待后继任务。你可以在同一个try声明中等待一个祖先任务和它的后继任务。


 
Task Cancellation
在Task类中，取消涉及到代表一个可以取消的操作的用户委托与请求取消的代码之间的联合。一个成功的取消涉及到调用CancellationTokenSource.Cancel方法的请求代码，和以一个及时的方式终结操作的用户委托。你可以通过以下几种方式终结操作：
•	通过简单地从委托中返回。在大部分情况下这很有效，然而一个任务以这种方式取消会直接过渡到TaskStatus.RanToCompletion状态，而不是TaskStatus.Canceled状态。
•	通过抛出一个OperationCanceledException异常。推荐的方式是使用ThrowIfCancellationRequested方法。一个任务以这种方式取消将会过渡到Canceled状态，调用代码可以用这个状态来证明任务响应过取消请求。
当一个任务实例观察到一个代码抛出的OperationCanceledException异常，它会比较这个异常的token和创建任务自身时传递的token，如果一样，并且token的IsCancellationRequested属性返回true，则任务会接收取消通知并且过渡到Canceled状态。
如果你不使用一个Wait或者WaitAll方法来等待任务，则任务仅仅设置它的状态为Canceled。
如果等待一个过渡到Canceled状态的任务，则会抛出一个TaskCanceledException异常（包裹在一个AggregateException异常里）。注意：这个异常可以指示这是一个成功的取消，而不是一个失败的情况。因此，任务的Exception属性返回null。
如果token的IsCancellationRequested属性返回false或者如果异常的token和任务的token不匹配，OperationCanceledException被当作一个普通的异常，会导致任务过渡到一个失败Faulted的状态。同时注意：其他异常的出现也会导致任务过渡到一个失败Faulted的状态。可以使用Status属性来得到一个已完成的任务的状态。 
Exception Handling (Task Parallel Library)
运行在一个任务中的用户代码抛出的未处理的异常会在当你使用其中一个静态或者实例方法Task.Wait/Wait时扩散（广播）回调用线程，你可以通过把Wait调用包裹在一个try/catch声明中来处理它们。如果一个任务是附加子任务的父任务，或者你在等待多个任务，多个异常会被抛出。
为了把所有的异常扩散回调用线程，Task框架把它们包裹在一个AggregateException实例中。AggregateException异常有一个InnerExceptions属性，可以被枚举来检查所有被抛出的原始异常，并且独立的处理（或者不处理）每一个。也可以用AggregateException.Handle方法来处理原始的异常。
即使只有一个异常，也会包裹在一个AggregateException实例中。
你可以通过仅仅捕捉AggregateException而不观察任何内部异常，来避免未处理的异常。然而，不建议这样做，因为这与在非并行的情况中捕捉基类Exception类是相似的。捕捉一个异常而不采取任何特定的行动去从中恢复，会使程序进入一个不可预测的状态。
如果你不想要调用Task.Wait/Wait方法来等待任务的完成，你也可以从任务的Exception属性获取AggregateException异常。
如果不等待一个任务来广播异常，或者访问它的Exception属性，则在任务被垃圾收集的时候，异常会根据.NET的异常机制（政策）上升。

Using the Handle Method to Filter Inner Exceptions
可以使用AggregateException.Handle 方法来过滤那些你可以把它当作“已处理”的异常。检查异常的类型，它的Message属性，或者任何关于异常的信息，来决定这个异常是否是温和的。任何这个委托返回false的异常，会在AggregateException.Handle方法返回之后立即被重新抛出到一个新的AggregateException实例中。


Observing Exceptions by Using the Task.Exception Property
如果一个任务完成后是TaskStatus.Faulted状态，可以检查它的Exception属性来发现错误是由哪个特定的异常引起的。观察Exception属性的一个好的方式是使用只在祖先任务是失败状态才会运行的后继任务。
 

