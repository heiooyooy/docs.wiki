Threading Model
Overview and the Dispatcher
通常，WPF程序始于两个线程，一个负责呈现，另一个负责管理UI。呈现线程有效地运行在后台，同时UI线程接收输入，处理事件，绘制屏幕以及运行程序代码。大部分程序使用单个UI线程，尽管在某些情况下，最好使用多个。
UI线程将工作项目排序进一个称为Dispatcher的对象。Dispatcher根据优先级选择工作项并一个接一个地运行它们直到完成。每个UI线程至少拥有一个Dispatcher，每个Dispatcher只能在一个线程上执行工作项。
创建一个响应快速，用户友好的程序的诀窍是通过尽量维持小的工作项来最大化Dispatcher的产能。这种方式下，工作项不会长期堆积在Dispatcher排队等待处理。任何输入和响应之间的延迟都会干扰用户。
WPF应该如何处理大型操作？如果代码涉及一个巨大的运算或者需要查询一个远程服务器上的数据库？通常，答案是在一个单独的线程上处理大型操作，使UI线程保持空闲来处理在Dispatcher中排队的工作项。当大型操作完成时，它可以将它的结果报告给UI线程来显示。
历史地，Windows只允许创建UI元素的线程访问这些UI元素。这意味着负责长时间运行的任务的后台线程不能在它完成的时候更新UI元素。Windows这样做是为了确保UI组件的完整性。一个ListBox在绘制期间，如果它的内容被一个后台线程更新，会看起来很奇怪。
WPF有一个内置的互斥机制，来加强这一协调。WPF中的大部分类衍生自DispatcherObject类。在构造的时候，DispatcherObject储存了一个与当前运行线程链接的Dispatcher对象的引用。作为结果是，DispatcherObject对象与创建它的线程相关联。在程序执行期间，DispatcherObject可以调用它的VerifyAccess公开方法。VerifyAccess方法检查当前线程关联的Dispatcher，并将它与构造时存储的Dispatcher引用作比较。如果他们不匹配，VerifyAccess方法抛出异常。VerifyAccess的意图是在每个属于DispatcherObject的方法的一开始被调用。
如果只有一个线程可以修改UI，那么后台线程如果与用户交互？一个后台线程可以请求UI线程帮它执行一个操作。这通过给UI线程的Dispatcher注册一个工作项来实现。Dispatcher提供两个方法来注册工作项：Invoke和BeginInvoke。两个方法都调度/安排一个委托用于执行。Invoke是一个同步调用 - 它直到UI线程完成委托之后才返回。BeginInvoke是异步的，立即返回。
Dispatcher根据优先级来排序它的队列中的元素。当增加一个元素到Dispatcher队列的时候可以指定10个级别。这些优先级别由DispatcherPriority枚举值维护。
 
.NET Design Patterns 
Abstract Factory
Definition
提供一个接口用来创建一家族相关或者依赖的对象，而不用指定他们的准确类型。
例如：
食草动物，食肉动物
abstract class Herbivore
{
}

abstract class Carnivore
{
public abstract void Eat(Herbivore h);
}


class Wildebeest : Herbivore
{
}

class Lion : Carnivore
{
public override void Eat(Herbivore h)
{
Console.WriteLine(this.GetType().Name + " eats " + h.GetType().Name);
}
}

class Bison : Herbivore
{
}

class Wolf : Carnivore
{
public override void Eat(Herbivore h)
{
Console.WriteLine(this.GetType().Name + " eats " + h.GetType().Name);
}
}
 
一个世界工厂（父类工厂），它可以创建食草动物和食肉动物。
abstract class ContinentFactory
{
public abstract Herbivore CreateHerbivore();
public abstract Carnivore CreateCarnivore();
}

其中，非洲工厂和美国工厂分别拥有自己的食草动物和食肉动物：
class AfricaFactory : ContinentFactory
{
public override Herbivore CreateHerbivore()
{
return new Wildebeest();
}
public override Carnivore CreateCarnivore()
{
return new Lion();
}
}

class AmericaFactory : ContinentFactory
{
public override Herbivore CreateHerbivore()
{
return new Bison();
}
public override Carnivore CreateCarnivore()
{
return new Wolf();
}
}

 
消费客户：
class AnimalWorld
{
private Herbivore _herbivore;
private Carnivore _carnivore;

// Constructor
public AnimalWorld(ContinentFactory factory)
{
_carnivore = factory.CreateCarnivore();
_herbivore = factory.CreateHerbivore();
}

public void RunFoodChain()
{
_carnivore.Eat(_herbivore);
}
}


 
Factory Method
Definition
定义创建对象的接口，但是让子类决定实例化哪个类。工厂方法允许类推迟实例化到子类。
产品类：
abstract class Product
{
}

class ConcreteProductA : Product
{
}

class ConcreteProductB : Product
{
}

工厂类：
abstract class Creator
{
public abstract Product FactoryMethod();
}

class ConcreteCreatorA : Creator
{
public override Product FactoryMethod()
{
return new ConcreteProductA();
}
}

class ConcreteCreatorB : Creator
{
public override Product FactoryMethod()
{
return new ConcreteProductB();
}
}

