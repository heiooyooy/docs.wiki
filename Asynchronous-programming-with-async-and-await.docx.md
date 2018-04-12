Async and Await
Introducing the Keywords
public async Task DoSomethingAsync()
{
  // In the Real World, we would actually do something...
  // For this example, we're just going to (asynchronously) wait 100ms.
  await Task.Delay(100);
}
The “async” keyword enables the “await” keyword in that method and changes how method results are handled. That’s all the async keyword does! It does not run this method on a thread pool thread, or do any other kind of magic. The async keyword only enables the await keyword (and manages the method results).
The beginning of an async method is executed just like any other method. That is, it runs synchronously until it hits an “await” (or throws an exception).
The “await” keyword is where things can get asynchronous. Await is like a unary operator: it takes a single argument, an awaitable (an “awaitable” is an asynchronous operation). Await examines that awaitable to see if it has already completed; if the awaitable has already completed, then the method just continues running (synchronously, just like a regular method).
If “await” sees that the awaitable has not completed, then it acts asynchronously. It tells the awaitable to run the remainder of the method when it completes, and then returns from the async method.
Later on, when the awaitable completes, it will execute the remainder of the async method. If you’re awaiting a built-in awaitable (such as a task), then the remainder of the async method will execute on a “context” that was captured before the “await” returned.
I like to think of “await” as an “asynchronous wait”. That is to say, the async method pauses until the awaitable is complete (so it waits), but the actual thread is not blocked (so it’s asynchronous).
 
Awaitables
As I mentioned, “await” takes a single argument - an “awaitable” - which is an asynchronous operation. There are two awaitable types already common in the .NET framework: Task<T> and Task.
One important point about awaitables is this: it is the type that is awaitable, not the method returning the type. In other words, you can await the result of an async method that returns Task … because the method returns Task, not because it’s async. So you can also await the result of a non-async method that returns Task:
public async Task NewStuffAsync()
{
  // Use await and have fun with the new stuff.
  await ...
}

public Task MyOldTaskParallelLibraryCode()
{
  // Note that this is not an async method, so we can't use await in here.
  ...
}

public async Task ComposeAsync()
{
  // We can await Tasks, regardless of where they come from.
  await NewStuffAsync();
  await MyOldTaskParallelLibraryCode();
}
Tip: If you have a very simple asynchronous method, you may be able to write it without using the await keyword (e.g., using Task.FromResult). If you can write it without await, then you should write it without await, and remove the async keyword from the method. A non-async method returning Task.FromResult is more efficient than an async method returning a value.
 
Return Types
Async methods can return Task<T>, Task, or void. In almost all cases, you want to return Task<T> or Task, and return void only when you have to.
Why return Task<T> or Task? Because they’re awaitable, and void is not. So if you have an async method returning Task<T> or Task, then you can pass the result to await. With a void method, you don’t have anything to pass to await.
You have to return void when you have async event handlers.
You can also use async void for other “top-level” kinds of actions - e.g., a single “static async void MainAsync()” for Console programs. However, this use of async void has its own problem; see Async Console Programs. The primary use case for async void methods is event handlers.

Returning Values
Async methods returning Task or void do not have a return value. Async methods returning Task<T> must return a value of type T:
public async Task<int> CalculateAnswer()
{
  await Task.Delay(100); // (Probably should be longer...)

  // Return a type of "int", not "Task<int>"
  return 42;
}
 
Context
In the overview, I mentioned that when you await a built-in awaitable, then the awaitable will capture the current “context” and later apply it to the remainder of the async method. What exactly is that “context”?
Simple answer:
1.	If you’re on a UI thread, then it’s a UI context.
2.	If you’re responding to an ASP.NET request, then it’s an ASP.NET request context.
3.	Otherwise, it’s usually a thread pool context.
Complex answer:
1.	If SynchronizationContext.Current is not null, then it’s the current SynchronizationContext. (UI and ASP.NET request contexts are SynchronizationContext contexts).
2.	Otherwise, it’s the current TaskScheduler (TaskScheduler.Default is the thread pool context).
What does this mean in the real world? For one thing, capturing (and restoring) the UI/ASP.NET context is done transparently:
// WinForms example (it works exactly the same for WPF).
private async void DownloadFileButton_Click(object sender, EventArgs e)
{
  // Since we asynchronously wait, the UI thread is not blocked by the file download.
  await DownloadFileAsync(fileNameTextBox.Text);

  // Since we resume on the UI context, we can directly access UI elements.
  resultTextBox.Text = "File downloaded!";
}
This is great for event handlers, but it turns out to not be what you want for most other code (which is, really, most of the async code you’ll be writing).
 
Avoiding Context
Most of the time, you don’t need to sync back to the “main” context. Most async methods will be designed with composition in mind: they await other operations, and each one represents an asynchronous operation itself (which can be composed by others). In this case, you want to tell the awaiter to not capture the current context by calling ConfigureAwait and passing false, e.g.:
private async Task DownloadFileAsync(string fileName)
{
  // Use HttpClient or whatever to download the file contents.
  var fileContents = await DownloadFileContentsAsync(fileName).ConfigureAwait(false);

  // Note that because of the ConfigureAwait(false), we are not on the original context here.
  // Instead, we're running on the thread pool.

  // Write the file contents out to a disk file.
  await WriteToDiskAsync(fileName, fileContents).ConfigureAwait(false);
  // The second call to ConfigureAwait(false) is not *required*, but it is Good Practice.
}

// WinForms example (it works exactly the same for WPF).
private async void DownloadFileButton_Click(object sender, EventArgs e)
{
  // Since we asynchronously wait, the UI thread is not blocked by the file download.
  await DownloadFileAsync(fileNameTextBox.Text);

  // Since we resume on the UI context, we can directly access UI elements.
  resultTextBox.Text = "File downloaded!";
}
The important thing to note with this example is that each “level” of async method calls has its own context. DownloadFileButton_Click started in the UI context, and called DownloadFileAsync. DownloadFileAsync also started in the UI context, but then stepped out of its context by calling ConfigureAwait(false). The rest of DownloadFileAsync runs in the thread pool context. However, when DownloadFileAsync completes and DownloadFileButton_Click resumes, it does resume in the UI context.
A good rule of thumb is to use ConfigureAwait(false) unless you know you do need the context.
Async Composition
So far, we’ve only considered serial composition: an async method waits for one operation at a time. It’s also possible to start several operations and await for one (or all) of them to complete. You can do this by starting the operations but not awaiting them until later:
public async Task DoOperationsConcurrentlyAsync()
{
  Task[] tasks = new Task[3];
  tasks[0] = DoOperation0Async();
  tasks[1] = DoOperation1Async();
  tasks[2] = DoOperation2Async();

  // At this point, all three tasks are running at the same time.

  // Now, we await them all.
  await Task.WhenAll(tasks);
}

public async Task<int> GetFirstToRespondAsync()
{
  // Call two web services; take the first response.
  Task<int>[] tasks = new[] { WebService1Async(), WebService2Async() };

  // Await for the first one to respond.
  Task<int> firstTask = await Task.WhenAny(tasks);

  // Return the result.
  return await firstTask;
}
By using concurrent composition (Task.WhenAll or Task.WhenAny), you can perform simple concurrent operations. You can also use these methods along with Task.Run to do simple parallel computation. However, this is not a substitute for the Task Parallel Library - any advanced CPU-intensive parallel operations should be done with the TPL.
 
The following characteristics summarize what makes the previous example an async method.
•	The method signature includes an async modifier.
•	The name of an async method, by convention, ends with an "Async" suffix.
•	The return type is one of the following types:
o	Task<TResult> if your method has a return statement in which the operand has type TResult.
o	Task if your method has no return statement or has a return statement with no operand.
o	Void if you're writing an async event handler.
o	Any other type that has a GetAwaiter method (starting with C# 7).
For more information, see "Return Types and Parameters" later in this topic.
•	The method usually includes at least one await expression, which marks a point where the method can't continue until the awaited asynchronous operation is complete. In the meantime, the method is suspended, and control returns to the method's caller. The next section of this topic illustrates what happens at the suspension point.
Threads
Async方法意在作为非-阻塞的操作。Async方法中的一个await 表达式不会阻塞当前的线程，当被等待的任务运行的时候。取而代之的，await 表达式把方法剩余的部分标记为一个后续，并把控制权返回给调用Async方法的调用者。
async 和await 关键字不会造成额外的线程被创建。Async方法不要求多线程，因为一个Async方法不运行在它自己的线程之上。方法运行在当前的同步上下文上，并只在方法活跃的时候使用线程上的时间。你可以使用Task.Run来把CPU-bound的工作移到一个后台线程，但是后台线程对正在等待结果可用的进程没有帮助。

 
Avoid Async Void
空返回的Async方法仅用于特殊的目的：用于异步事件处理函数。事件处理函数有返回值是不合理且没有意义的。
Async空方法有不同的错误处理语义。当一个Async Task或者Async Task<T>方法抛出异常的时候，异常被捕捉并存放到Task对象。而使用Async空方法的时候，由于没有Task对象，因此任何从Async空方法中抛出的异常都会直接在Async空方法开始的同步上下文（SynchronizationContext）上被触发。
这些异常可以使用AppDomain.UnhandledException或者相似的用语GUI/ASP.NET程序的catch-all事件来观察，但是使用这些事件来处理常规的异常是很难维护的。
Async空方法有不同的组合语义。返回Task或者Task<T>的Async方法可以轻易的使用await,Task.WhenAny, Task.WhenAll等来组合。而返回空的Async方法不能提供一个简单的方式在他们完成的时候通知调用代码。开始多个Async空方法很简单，但是要确定他们什么时候完成却很难。Async空方法会在他们开始和结束的时候通知他们的同步上下文，但是一个自定义的同步上下文对于常规的程序代码来说是一个复杂的解决方案。
Async空方法不容易测试。 
Async All the Way
Async All the Way意味着在没有慎重考虑结果的情况下不应该混合同步和异步代码。具体的说，通过调用Task.Wait或者Task.Result来阻塞异步代码通常是一个坏主意。
A Common Deadlock Problem When Blocking on Async Code
public static class DeadlockDemo
{
private static async Task DelayAsync()
{
await Task.Delay(1000);
}
// This method causes a deadlock when called in a GUI or ASP.NET context.
public static void Test()
{
// Start the delay.
var delayTask = DelayAsync();
// Wait for the delay to complete.
delayTask.Wait();
}
}

造成死锁的根源是await处理上下文的方式。默认的，当等待一个未完成的Task，当前的“上下文”被捕捉并在Task完成的时候用来恢复方法。这个上下文是当前的同步上下文（SynchronizationContext），除非它是空，空的时候则是当前的TaskScheduler。GUI和ASP.NET程序有一个同步上下文，它只允许同一时间运行一块代码。当await完成的时候，它尝试在捕捉到的上下文上执行Async方法剩余的部分。但这个上下文中已经有一个线程，这个线程正在（同步地）等待Async方法完成。它们相互等待对方，造成了死锁。
注意，控制台程序不会造成这个死锁。是因为控制台程序拥有线程池同步上下文，而不是一个一次一块代码的同步上下文（one-chunk-at-a-time SynchronizationContext），因此当等待完成的时候，他在一个线程池的线程上调度Async方法剩余的部分。这个方法可以完成，即完成它返回的Task，而不会造成死锁。
每个Task都会存储一组异常。当你await一个Task的时候，第一异常会被重新抛出，因此你可以捕捉到这个特定的异常类型（比如：InvalidOperationException）。然而，当你使用Task.Wait或Task.Result同步地阻塞一个Task的时候，所有的异常都会被包裹进一个AggregateException并抛出。 
Configure Context
上下文的行为除了造成死锁，还会造成另外一个问题 - 性能。一个异步GUI程序变大，你会发现很多async方法的小部分都在使用GUI线程作为他们的上下文。
为了缓解这个问题，尽可能地await一个ConfigureAwait。

async Task MyMethodAsync()
{
// Code here runs in the original context.
await Task.Delay(1000);
// Code here runs in the original context.
await Task.Delay(1000).ConfigureAwait(false);
// Code here runs without the original
// context (in this case, on the thread pool).
}

通过使用ConfigureAwait，你允许一小部分的并行：一些异步代码可以与GUI线程平行运行，而避免不断地用小部分的工作来纠缠GUI线程。
除了性能因素之外，ConfigureAwait还有一个重要的作用：避免死锁。如之前的例子，在DelayAsync方法中的代码上加上ConfigureAwait（false），可以避免死锁。这个时候，当await完成，它会尝试在线程池上下文中执行async方法剩余的部分。
如果你可以在一个方法中的某个点使用ConfigureAwait，那么建议在方法中的这个点之后的所有await上使用ConfigureAwait。
只有在等待一个未完成的任务的时候才会捕捉上下文，如果一个任务已经完成，那么不会捕捉上下文。某些Task可能完成的比预期的快，那么你需要优雅地处理一个在等待之前就已经完成的Task。
async Task MyMethodAsync()
{
// Code here runs in the original context.
await Task.FromResult(1);
// Code here runs in the original context.
await Task.FromResult(1).ConfigureAwait(continueOnCapturedContext: false);
// Code here runs in the original context.
await Task.Delay(1).ConfigureAwait(continueOnCapturedContext: false);
// Code here might or might not run in the original context.
// The same is true when you await any Task that might complete very quickly.
}
 
在await之后的代码需要用到上下文的时候不应该使用ConfigureAwait。对GUI程序来说，包括任何操作GUI元素，写入数据绑定的属性或依赖于GUI特定的类型比如Dispatcher/CoreDispatcher的代码。
每个async方法都有它自己的上下文，因此一个async方法调用另一个async方法，它们的上下文是独立的。


