EventWaitHandle
EventWaitHandle 类通过发送信号和等待信号来与其他线程进行通信。Event wait handles是可以被标记（开门，关门）的事件等待句柄，来释放一个或多个等待的线程。在它被标记（开门）之后，可以手动或者自动重置（即关门）。EventWaitHandle 类可以表示一个本地event wait handle或者一个命名的系统event wait handle（命名事件或者系统事件，对所有进程可见）。
本地和命名event wait handle都使用系统同步对象（由SafeWaitHandle 保护并确保资源被释放）。可以在使用完对象之后调用Dispose方法来立即释放资源。
Event Wait Handles That Reset Automatically
当创建EventWaitHandle 对象 的时候指定EventResetMode.AutoReset 来创建一个自动关门的事件。如它的名字所示，一个同步事件开门释放单个等待线程之后自动关门。通过调用事件的Set方法来标记事件（开门）。
自动重置（关门）的事件通常用来一次为单个线程提供对资源的单独访问。一个线程通过调用WaitOne 方法来请求资源。如果没有其他线程持有这个等待句柄，方法返回true，调用线程拥有对资源的控制权。
Important
As with all synchronization mechanisms, you must ensure that all code paths wait on the appropriate wait handle before accessing a protected resource. Thread synchronization is cooperative.
当没有线程在等待的时候，如果一个自动关门事件被开门，它会保持开门的状态，直到一个线程尝试等待它。事件释放线程并立即关门，阻塞随后的线程。

Event Wait Handles That Reset Manually
当创建EventWaitHandle 对象 的时候指定EventResetMode. ManualReset  来创建一个手动关门的事件。如它的名字所示，同步事件必须在它被开门之后手动关门。在调用Reset 方法关门之前，在事件句柄上等待的线程可以立即执行而不被阻塞。
一个手动关门事件就像一个围栏的大门。当事件没有开门，在句柄上等待的线程被阻塞，就像围栏里的马。当事件通过调用 Set 方法被开门，所有等待的线程才可以自由执行。事件保持开门的状态，直到它的Reset 方法被调用。这使手动关门事件变成一个理想的方式来持有线程，这些线程在某个线程完成一个任务之前必须等待。
正如马离开围栏，释放的线程被操作系统调度和恢复执行需要时间。如果在所有的线程恢复执行之前调用Reset 方法，剩下的线程又重新被阻塞。哪些线程被恢复而哪些被阻塞取决于一些随机的因素，比如系统的负载，等待scheduler 的线程的数量等等。这对在打开事件之后就结束的线程来说不会成为问题，这也是最常用的方式。如果你希望打开事件的线程在所有等待的线程被恢复之后开始一个新的任务的话，你必须阻塞它，直到所有等待的线程被恢复。否则，会造成一个竞争情况，代码的行为将变得不可预测。

Features Common to Automatic and Manual Events
 通常，在一个未被阻塞的线程调用Set 方法之前，会有一个或者多个线程等待在一个EventWaitHandle 上，调用Set 方法之后释放一个或者多个等待的线程（自动关门事件），或者所有的线程（手动关门事件）。一个线程可以打开一个EventWaitHandle 并等待它，作为一个原子操作，通过调用WaitHandle.SignalAndWait 静态方法。
EventWaitHandle 对象可以和WaitHandle.WaitAll和WaitHandle.WaitAny静态方法一起使用。由于EventWaitHandle 和Mutex都继承自WaitHandle，他们都可以使用这些方法。

Named Events
Windows操作系统允许event wait handles拥有名字。一个命名的事件是系统范围的。也就是，一旦创建了一个命名的事件，它对所有进程的所有线程可见。因此，命名事件可以用来同步进程之间和线程之间的活动。
可以通过其中一个构造函数来指定一个事件名字来创建一个表示命名的系统事件的EventWaitHandle 对象。
Note
由于命名的事件是系统级的，所以有可能会有多个EventWaitHandle 对象表示相同的命名事件。每次调用一个构造函数的时候，或者OpenExisting 方法，一个新的EventWaitHandle 对象被创建。指定相同的名字会重复创建度多个对象，表示相同的命名事件。
建议在使用命名事件的时候需要谨慎。由于他们是系统级的，另一个使用相同名字的进程可能会阻塞你的线程。在系统及其上执行的恶意代码可以利用这个作为“拒绝服务攻击”的基础。
使用访问控制安全性来保护一个表示命名事件的EventWaitHandle 对象，通过使用一个指定一个EventWaitHandleSecurity 对象的构造函数。你也可以通过使用SetAccessControl 方法来提供访问控制安全性，但是这在创建EventWaitHandle 和保护它的时间之间留下了一个脆弱的窗口时期。使用访问控制安全性来保护事件可以帮助防御恶意攻击，但并没有解决无意的命名冲突的问题。 

Note
Unlike the EventWaitHandle class, the derived classes AutoResetEvent and ManualResetEvent can represent only local wait handles. They cannot represent named system events.

AutoResetEvent
AutoResetEvent类表示一个本地wait handle event，当被标记（开门）之后，释放单个等待的线程，然后自动重置（关门）。这个类表示它父类 EventWaitHandle的一个特殊的case。
一个AutoResetEvent对象在一个等待线程被释放之后，自动被系统重置为非-标记（关门）。如果没有线程在等待，那么这个事件对象的状态会保持为开门。 AutoResetEvent corresponds to a Win32 CreateEvent call, specifying false for the bManualReset argument.

ManualResetEvent&ManualResetEventSlim
ManualResetEvent类表示一个本地wait handle event，当被标记（开门）之后，必须手动重置（关门）。这个类表示它父类 EventWaitHandle的一个特殊的case。
一个ManualResetEvent对象会保持开门的状态，直到它的EventWaitHandle.Reset方法被调用。任何数量的等待线程，或者在它开门之后在这个事件上等待的线程，都可以在它的状态是开门的情况下被释放。 ManualResetEvent corresponds to a Win32 CreateEvent call, specifying true for the bManualReset argument.
在.NET 4之后，你可以使用ManualResetEventSlim 类来给 （当等待的时间预计非常短暂，并且事件不会跨越进程的边界的情况） 提供更好的性能。ManualResetEventSlim 在事件被开门的时候使用busy spinning for a short time。当等待时间很短暂时，spinning比使用wait handles等待更节约开销。然而，当事件不在一个特定的时间范围内被开门，则ManualResetEventSlim 会求助于一个常规的event handle wait。
 
CountdownEvent
CountdownEvent是一个同步原语（原始同步对象），在它被标记（开门）特定次数之后，解锁它的等待线程。CountdownEvent用于那些你不得不使用ManualResetEvent或者ManualResetEventSlim并且手动递减一个变量然后标记（开门）事件的情况。比如，在一个fork/join情况中，你可以创建一个标记总数为5的CountdownEvent，然后在线程池中开始5个工作项，并且在每个工作项完成的时候调用Signal。每次对Signal的调用都会减少1个标记数量。在主线程中，对Wait 的调用会一直阻塞，直到标记总数变成0。
 
Thread-Safe Collections
.NET 4引入了System.Collections.Concurrent命名空间，包含了一系列线程安全并且可伸缩的集合类。多个线程可以安全有效地从这些集合中增加或移出项，而不需要额外的同步代码。当写新代码的时候，在需要多个线程并发地读写集合的时候尽可能 使用这些并发集合类。如果只是单纯的从一个共享集合中读取数据的话，使用System.Collections.Generic命名空间中的类。我们建议你不要使用1.0的集合，除非你的目标是.NET Framework 1.1 或更早的运行时。
Thread Synchronization in the .NET Framework 1.0 and 2.0 Collections
.NET Framework 1.0引入的集合在System.Collections命名空间中。这些集合，包括常用的ArrayList 和 Hashtable，通过 Synchronized 属性提供了一些线程安全性，它返回一个包裹了集合的线程安全包裹器。包裹器通过在每次增加或者移出的操作时锁定整个集合来实现锁。因此，每个尝试访问集合的线程都必须等待轮到它的时候，接管一个锁。这不是可伸缩的，并且在大集合的时候会造成巨大的性能损失。同时，对于竞争的情况，这个设计也没有完全受保护。
.NET Framework 1.0引入的集合在 System.Collections.Generic 命名空间中。包括 List<T>, Dictionary<TKey,TValue>等等。这些类提供了改进的线程安全性以及性能，相对于.NET 1.0的类来说。然而，.NET 2.0的集合类不提供任何线程同步，当在多个线程上并发地增加或者移出项的时候，必须提供同步的代码。
多线程操作的时候，建议.NET 4.0的并发集合类，因为他们不仅提供了类型安全，同时提供了更高的效率已经完整的线程安全。
Fine-Grained（细粒度） Locking and Lock-Free Mechanisms
一些并发集合类使用轻量的同步机制比如SpinLock, SpinWait, SemaphoreSlim，以及CountdownEvent（.NET 4.0中新引入的同步类）。这些同步类通常在把线程放到真正的等待状态之前，在一个简短的周期里使用busy spinning 。当等待的时间预计翡翠短暂的时候，spinning 的计算开销要比waiting小的多，waiting涉及一个昂贵的核心转换。对于那些使用spinning的集合类，效率意味着多个线程可以以一个很高的频率增加和移除项。For more information about spinning vs. blocking, see SpinLock and SpinWait.
ConcurrentQueue<T> 和ConcurrentStack<T> 根本不使用锁。相反，他们依赖于一个Interlocked 操作来实现线程安全。
 
注意：
由于并发集合类支持ICollection，他们提供了IsSynchronized 以及SyncRoot属性的实现，尽管这些属性是不相关的。IsSynchronized 总是返回false，SyncRoot总是返回null。
Type	Description
BlockingCollection<T>
为任何实现了 IProducerConsumerCollection<T>的类型提供边界和阻塞的功能。For more information, see BlockingCollection Overview.

ConcurrentDictionary<TKey,TValue>
键值对的集合的线程安全的实现。
ConcurrentQueue<T>
FIFO (first-in, first-out)先进先出队列的线程安全的实现。
ConcurrentStack<T>
a LIFO (last-in, first-out)后进先出栈的线程安全的实现。
ConcurrentBag<T>
无顺序元素集合的线程安全的实现。
IProducerConsumerCollection<T>
一个类型要在BlockingCollection中使用则必须要实现的接口。


 
BlockingCollection Overview
BlockingCollection<T> 是一个线程安全的集合类，提供了以下特性：
•	生产者-消费者模式（Producer-Consumer pattern）的实现。
•	在多个线程并发地增加和获取项。
•	可选的最大容量。
•	当集合为空或者null的时候阻塞插入和移除操作。
•	插入或者移除的”try”操作不会阻塞或者根据一个特定的时间范围内阻塞。
•	封装任何实现了IProducerConsumerCollection<T>的类型的集合。
•	使用取消tokens来取消。
•	使用foreach的两种枚举方式：
1.	只读枚举
2.	当items被枚举之后移除items的枚举。
Bounding and Blocking Support
BlockingCollection<T> 支持边界和阻塞。边界意味着你可以设置集合的最大容量。边界在特定的情况下非常重要，因为它允许你控制内存中集合的最大大小，并且防止生产线程比消费线程走的太前（prevents the producing threads from moving too far ahead of the consuming threads）。
多个线程或者任务可以并发地增加items到集合中，当集合到它指定的最大容量时，生产线程会被阻塞，直到一个item被移除。多个消费者可以并发地移除items，当集合变空时，消费者线程会被阻塞，直到一个生产者增加一个item。一个生产者线程可以调用CompleteAdding 来指示不会再有新的items被增加。消费者监视IsCompleted属性来获知集合是空并且不会再有新的items加入。
Timed Blocking Operations
在一个边界的集合上，定时阻塞的 TryAdd 和TryTake 方法尝试增加或者获取一个item。如果item可用，则它被放到以引用的方式传递进去的变量中，方法返回true。如果在指定的超时时间之后没有取得item，则方法返回false。线程可以在再次访问集合之前自由地做其它有用的工作。 
Cancelling Add and Take Operations
增加和获取通常在一个循环中执行。你可以通过传递一个CancellationToken 到TryAdd 或TryTake方法，然后在每次迭代上检查token的IsCancellationRequested属性，来取消循环。如果值是true，可以清理任何资源，并退出循环，来响应取消请求。
Specifying the Collection Type
当你创建一个BlockingCollection<T>，不仅可以指定边界容量，也可以指定使用的集合的类型。比如，你可以指定一个ConcurrentQueue<T> 用于先进先出的行为，或者一个 ConcurrentStack<T>用于后进先出的行为。可以使用任何实现了IProducerConsumerCollection<T>接口的集合类型。BlockingCollection<T>的默认集合类型是ConcurrentQueue<T>。
BlockingCollection<string> bc = new BlockingCollection<string>(new ConcurrentBag<string>(), 1000 );  
IEnumerable Support
BlockingCollection<T> 提供一个 GetConsumingEnumerable方法来允许消费者使用foreach来移除items，直到集合完成，即集合为空或者不再有items被增加。
Using Many BlockingCollections As One
对于一个消费者需要同时从多个集合获取items的情况，可以创建BlockingCollection<T> 的数组，并使用静态方法如 TakeFromAny 和AddToAny来从数组中的任何集合增加或者获取items。如果一个集合被阻塞，方法立即尝试另一个集合，直到找到一个可以执行操作的集合。
 
When to Use a Thread-Safe Collection
.NET 4引入了5个新的集合类型，特殊设计用于支持多线程的增加和移除操作。为了实现线程安全，这些新的类型使用多种有效的锁止和释放锁的同步机制。同步会给一个操作增加开销。开销的总数依赖于所使用的同步的类型，所执行的操作的类型，以及其它因素比如并发地访问一个集合的线程的数量。
在一些情况中，同步的开销是微不足道的，并允许多线程的类型在比它等效的由一个外部锁保护的非线程安全的方式执行地更快并且规模更大。在其它情况中，开销可能会造成线程安全的类型与它的外部锁，非线程安全的版本的执行和规模相当甚至更慢。
Pure producer-consumer scenario（纯粹的生产者-消费者情况）
任何给定的线程要么增加，要么移除元素，但不能同时做这两种事情。
Mixed producer-consumer scenario（混合的生产者-消费者情况）
任何给定的线程同时增加和移除元素。
Speedup（加速）
更快的算法性能，相对于相同情况下的其它类型。
Scalability（可伸缩性）
性能的提高，与计算机上的核心数成比例。一种算法，它在八个核上比在两个核心上执行更快。

ConcurrentQueue(T) vs. Queue(T)
在纯粹的生产者-消费者情况中，当每个元素的处理时间非常的小（很少的指令），那么ConcurrentQueue<T>可以提供适度的性能好处，相对于有一个外部锁的Queue<T>而言。在这种情况中，当一个专用线程在排队，另一个专用线程在出队的时候ConcurrentQueue<T>执行的最好。如果你不遵循这个规则，那么Queue<T>可能在多核计算机上比ConcurrentQueue<T>更快。
当处理时间在500FLOPS（floating point operations）或者更多的时候，这个“两线程”规则不适用于ConcurrentQueue<T>，这个时候会有很好的可伸缩性。Queue<T>在这种情况中不能很好的伸缩。
在混合的消费者-生产者情况中，当处理时间非常小，有一个外部锁的Queue<T> 比ConcurrentQueue<T>伸缩的更好。然而，当处理时间在500FLOPS左右或更多时，ConcurrentQueue<T>伸缩的更好。
ConcurrentStack vs. Stack
在纯粹的生产者-消费者情况中，当每个元素的处理时间非常的小，ConcurrentStack<T> 和有一个外部锁的Stack<T> 在一个专用线程入栈和一个专用线程出栈的时候执行的时间差不多。然而，当线程数量增加，两种类型都会变慢，由于增加的竞争，并且Stack<T>可能会比ConcurrentStack<T> 执行的更好。当处理时间在500FLOPS左右或更多时，则两种类型在差不多相同的频率上伸缩。
在混合的消费者-生产者情况中，ConcurrentStack<T> 在小工作量和大工作量上都执行的更快。
使用PushRange 和TryPopRange 可能会巨大地加速访问时间。
ConcurrentDictionary vs. Dictionary
通常，在任何从多个线程上并发地增加和更新键或值的情况都使用ConcurrentDictionary<TKey,TValue> 。在涉及频繁地更新和相对来说比较少的读取的情况，ConcurrentDictionary<TKey,TValue>通常提供适当的好处。在涉及很多读取和很多更新的情况，ConcurrentDictionary<TKey,TValue>通常在任何数量处理器的机器上都更快。
在涉及频繁更新的情况，你可以在ConcurrentDictionary<TKey,TValue>中增加并发的度，然后比较是否在更多核的机器上性能得到了增加。如果你改变并发的层级，尽量避免全局操作。
如果只是读取键或值，则Dictionary<TKey,TValue>更快，因为字典集没有在任何线程上被修改，也就没有同步的需求。
ConcurrentBag
在纯粹的生产者-消费者情况中，ConcurrentBag<T> 可能会比其它并发集合类型执行的更慢。
在混合的消费者-生产者情况中，ConcurrentBag<T>通常比其它并发集合类型更快，更有伸缩性，无论在小工作量还是大工作量的情况。
BlockingCollection
当需要阻塞和边界语义的时候，BlockingCollection<T> 通常比任何自定义的实现执行的更快。同时它支持丰富的取消，枚举和异常处理。

























