1.	自定义（强类型）元数据类型
a.	导出元数据类型中的属性必须与自定义导出特性中的属性匹配。
b.	导出组件不再需要声明[Export]，否则会导致重复。
   public interface IMessageSender
    {
        void Send(string message);
}
    public interface IMessageSenderMetadata
    {
        SenderEnum Type { get; }
}
    [MetadataAttribute]
    [AttributeUsage(AttributeTargets.Class, AllowMultiple = false)]
    public class MessageSenderAttribute : ExportAttribute
    {
        public MessageSenderAttribute() : base(typeof(IMessageSender)) 
        {
        }
        public SenderEnum Type { get; set; }
}
    public enum SenderEnum
    {
        EMail,
        TCP
}
    [MessageSender(Type = SenderEnum.EMail)]  
    public class EmailSender : IMessageSender
    {
        public void Send(string message)
        {
            MessageBox.Show("Invoke EmailSender Send() method : " + message);
        }
}
    [ImportMany(typeof(IMessageSender))]
public IEnumerable<Lazy<IMessageSender, IMessageSenderMetadata>> MessageSenders { get; set; }

 
2．	自定义（强类型）元数据类型
a.使用默认的元数据声明中的key和值要与自定义的元数据类型中定义的属性相匹配。
    public interface IMessageShower
    {
        void ShowMessage(string message);
}
    public interface IMessageShowerMetadata
    {
        ShowerType Type { get; }
}
    public enum ShowerType
    {
        Email,
        TCP
}
    [Export(typeof(IMessageShower))]
    [ExportMetadata("Type", ShowerType.Email)] 
    public class EmailShower : IMessageShower
    {
        public void ShowMessage(string message)
        {
            MessageBox.Show("This is message from EmailShower");
        }
}
[ImportMany(typeof(IMessageShower))]
IEnumerable<Lazy<IMessageShower, IMessageShowerMetadata>> _messageSenders;

public IEnumerable<Lazy<IMessageShower, IMessageShowerMetadata>> MessageSenders
{
   get { return _messageSenders; }

}
 
3．	使用默认元数据 （弱类型元数据（Using Weakly-Typed Metadata））
a.	默认元数据返回IDictionary<string, object>类型
    public interface IMessageDisplayer
    {
        string DisplayMessage();
}
    [Export(typeof(IMessageDisplayer))]
    [ExportMetadata("Type", "Email")]   
    public class EmailDisplayer : IMessageDisplayer
    {
        public string DisplayMessage()
        {
            return "Display Message From EMail";
  }
}


[ImportMany(typeof(IMessageDisplayer))]
    IEnumerable<Lazy<IMessageDisplayer, IDictionary<string, object>>> _messageDisplayer;
public IEnumerable<Lazy<IMessageDisplayer, IDictionary<string, object>>> MessageDisplayer
{
         get { return _messageDisplayer; }
}



 
CompositionContainer.SatisfyImportsOnce()
允许部件从容器中取符合的导出部件然后填充它自身所有的导入，而不需要将它自己添加到容器中。当组合成功的时候，导入部件被填充，但是它自身的导出对其他部件不可用，并且所有导入都不可以重组。
（不允许重组，即当新的可组合部件加入之后并不会刷新容器中的部件数组。）

CompositionContainer.ComposeParts()
将部件组合到容器中，从容器中取符合的导出部件然后填充它自身所有的导入，并且它自身的导出会对其他部件可用。它自身被标识为可重组的导入会被注册重组（即可以重组）。

（可以重组，当新的可组合部件加入目录并刷新目录之后，新的部件会被被自动导入，并用新的部件数组代替容器中原有的数组。
需要在Import的时候声明AllowRecomposition=true）


public static CompositionContainer Container;
public static DirectoryCatalog PluginCatalog;

string applocationPath = new System.IO.FileInfo(Assembly.GetExecutingAssembly().Location).Directory.ToString();
string fullpath = applocationPath + @"\Plugins";
PluginCatalog = new DirectoryCatalog(fullpath);
Container = new CompositionContainer(PluginCatalog);

新的部件加入到目录之后调用目录对象的Refresh方法：
PluginCatalog.Refresh();

 
Note:
使用FileSystemWatcher 类可以监听指定文件夹的状态，比如更新，创建，删除，重命名等。


FileSystemWatcher wather = new FileSystemWatcher(applocationPath);
wather.NotifyFilter = NotifyFilters.LastWrite;
wather.Filter = "*.dll";
wather.Changed += OnDirectoryChanged;
wather.EnableRaisingEvents = true;
private void OnDirectoryChanged(object sender, FileSystemEventArgs e)
{
try
{
wather.EnableRaisingEvents = false;
/* do my stuff once asynchronously */

directoryCatalog.Refresh();
}
finally
{
wather.EnableRaisingEvents = true;
}
}  
ImportingConstructor
使用构造函数参数导入部件时，默认使用Import，如果需要导入某个类型的多个部件到构造函数，需要在参数上加上[ImportMany]特性。

[ImportingConstructor]
public MessageSendersFactory (IMessageSender sender)
{
}

[ImportingConstructor]
public MessageSendersFactory ([ImportMany]IEnumerable<Lazy<IMessageSender, IMessageSenderMetadata>> senders)
{
}
