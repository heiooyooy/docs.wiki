Developing Windows Service Applications
Introduction to Windows Service Applications
微软Windows服务（原先为NT服务），允许你创建在Windows会话期间长时间运行的可执行程序。这些服务在计算机启动时自动开始，并且不显示任何用户界面。这使得为用户提供的服务或者你需要长时间运行的功能而不用干扰用户的时候很理想。也可以在安全行上下文上运行服务，为与登陆用户不同的特定用户帐号或者默认计算机帐号提供服务。
使用VS创建服务，在代码中定义什么样的命令可以发送给这个服务，以及在接收到这些命令时应该采取什么行动。可以发送给一个服务的命令包括：启动，暂停，恢复以及停止服务，也可以执行自定义的命令。
在创建和编译程序之后，可以通过运行命令行InstallUtil.exe并传递服务的可执行文件的目录来安装服务。然后可以使用Services Control Manager来启动，停止，暂停，恢复以及配置服务。You can also accomplish many of these same tasks in the Services node in Server Explorer or by using the ServiceController class.
服务应用程序功能与很多其它项目类型不同于以下几点：
•	一个服务程序项目所创建的编译的可执行文件必须被安装在服务器上，这样它才具有意义。不能直接debug一个服务。必须安装并启动服务，然后把服务的进程attach到编译器。
•	不同于其他类型的项目，必须为服务程序创建安装组件。安装组件在服务器上安装并注册服务，并通过Windows Services Control Manager为服务创建一个入口。
•	服务程序的Main方法必须发布项目包含的服务的Run命令。Run方法用于在合时的服务器上载入服务到Services Control Manager。如果使用项目模板，Windows Services这个方法已经自动写好。注意：载入服务和开始服务是两件不同的事情。
•	Windows服务程序运行在与登陆用户的交互站台（station）不同的window站台，一个window站台是一个安全的对象，它包含一个剪切板，一组全局的atoms，以及一组桌面对象。由于windows服务的站台不是一个交互站台，在一个windows服务中抛出的对话框不可见，可能导致程序停止响应。相似的，错误信息应该被记录在Windows事件日志，而不是触发一个用户交互。
.NET框架支持的Windows服务类不支持与交互站台的交互，也就是，登陆用户。NET框架也不包含表示站台和桌面的类。如果你的Windows服务必须要与其它站台交互，需要访问unmanaged Windows API。
The interaction of the Windows service with the user or other stations must be carefully designed to include scenarios such as there being no logged on user，or the user having an unexpected set of desktop objects. In some cases，it may be more appropriate to write a Windows application that runs under the control of the user.
•	Windows服务程序运行在他们自己的安全上下文，并且在用户登录安装这个服务的计算机之前就已经开始。需要仔细计划运行服务的用户帐户，一个运行在系统帐户下的服务比用户帐户下的有更多的权限和特权。




 
Windows Communication Foundation
What Is Windows Communication Foundation
Windows Communication Foundation (WCF) 是一个框架，用于构建面向服务的应用程序。借助 WCF，可以将数据作为异步消息从一个服务终结点发送至另一个服务终结点。服务终结点可以是由 IIS 承载的持续可用的服务的一部分，也可以是应用程序中承载的服务。终结点可以是一个从服务终结点请求数据的服务客户端。简单消息可以是作为 XML 发送的单个字符或单个单词，复杂消息可以是二进制数据流。一些示例方案包括：
•	处理企业事务的安全服务。
•	将当前数据提供给其他服务（例如流量报告或其他监视服务）的服务。
•	使两个人能够实时通信或交换数据的聊天服务。
•	轮询一个或多个服务以查找数据并将其以逻辑表现形式展示出来的面板应用程序。
•	将使用 Windows Workflow Foundation 实现的工作流作为 WCF 服务公开。
•	轮询服务以查找最新数据源的 Silverlight 应用程序。
虽然在 WCF存在之前就可以创建此类应用程序，但 WCF 使终结点的开发比以前更容易。总之，WCF 设计提供一种用于创建 Web 服务和 Web 服务客户端的可管理的方式。
Features of WCF
•	面向服务
使用 WS 标准的一个结果是，WCF 允许您创建面向服务的应用程序。面向服务的体系结构 (SOA) 依赖 Web 服务发送和接收数据。这些服务具有松耦合的常规优点，而不是从一个应用程序到另一个应用程序进行硬编码。松耦合关系意味着只要符合基本协定，则在任何平台上创建的任何客户端均可连接到所有服务。

•	互通性（兼容性）
WCF 实现 Web 服务互操作性/兼容性的现代行业标准。

•	多消息模式
采用多种模式之一交换消息。最常用的模式是请求/答复模式，其中一个终结点从另一个终结点请求数据，另一个终结点进行答复。还有其他模式，比如单向消息，其中只有一个终结点发送消息，而不期望得到答复。更复杂的模式是双工交换模式，在该模式下，两个终结点建立连接并来回发送数据，类似于即时消息传递程序。

•	服务元数据
WCF支持使用工业标准的特定形式来发布服务，比如WSDL,XML Schema以及WS-Policy。该元数据可用于自动生成并配置客户端，以便访问 WCF 服务。可通过 HTTP 和 HTTPS 来发布元数据，也可使用 Web 服务元数据交换标准来发布元数据。 
•	数据契约
由于 WCF 是使用 .NET Framework生成的，因此它也包括代码友好的方法，用于提供希望强制执行的协定。数据协定就是其中一种通用类型的协定。实质上，当您使用 Visual C# 或 Visual Basic 对服务进行编码时，处理数据的最简单方法是使用属于数据实体的属性创建表示该数据实体的类。WCF 包括一个以这种轻松的方式处理数据的综合系统。在创建了表示数据的类之后，服务自动生成元数据，来允许客户端顺应你所设计的数据类型。

•	安全性
可对消息进加密以保护隐私，而且可以要求用户对其自身进行身份验证，然后才允许接收消息。可使用众所周知的标准（如 SSL 或 WS-SecureConversation）实现安全性。

•	多种传输和编码方式
可通过多种内置传输协议和编码中的任意一种发送消息。最常用的协议和编码是使用超文本传输协议 (HTTP) 发送文本编码的 SOAP 消息，以便在万维网上使用。此外，WCF 还允许通过 TCP、命名管道或 MSMQ 发送消息。这些消息可以编码为文本，也可以使用优化的二进制格式。使用 MTOM 标准可有效地发送二进制数据。如果所提供的传输或编码都不符合您的需要，您可以创建自己的自定义传输或编码。

•	可靠的排队消息
WCF 支持使用可靠会话通过 Ws-reliable Messaging 实现和使用 MSMQ 的可靠的消息交换。

•	持久性消息
持久性消息决不会由于通信中断而丢失。持久性消息模式的消息会始终保存到数据库中。如果发生中断，数据库将允许您在恢复连接后恢复消息交换。此外，也可以使用 Windows Workflow Foundation (WF)来创建持久性消息。

•	事务
WCF 还使用三个事务模型之一来支持事务：WS-AtomicTtransactions、 System.Transactions 命名空间中的 API 以及 Microsoft 分布式事务协调器。

•	AJAX 和 REST 支持
REST 是不断发展的 Web 2.0 技术的一个示例。WCF 可以配置为处理未包装在 SOAP 信封中的“纯文本”XML 数据。WCF 还可以扩展以支持特定的 XML 格式，如 ATOM（流行的 RSS 标准），甚至支持非 XML 格式（如 JavaScript 对象表示法 (JSON)）。

•	扩展性
WCF 体系结构具有大量扩展点。如果需要额外功能，它还提供许多入口点，允许您自定义服务的行为。

WCF Integration with Other Microsoft Technologies
WCF 是一个灵活的平台。由于这一极强的灵活性，WCF 还在 Microsoft 的一些其他产品中得以利用。如果您也在使用这些产品中的任何产品，通过了解 WCF的基础知识，您会立即受益。
与 WCF 配对的第一项技术是 Windows Workflow Foundation (WF)。工作流简化应用程序开发的工作流中的步骤封装为"活动"。在 Windows Workflow Foundation的第一个版本中，开发人员必须为工作流创建主机。Windows Workflow Foundation 的下一版本与 WCF进行了集成，从而允许在 WCF 服务中轻松承载任何工作流；通过在 Visual Studio 2012中自动选择 WF/WCF 作为项目类型可实现此目的。
Microsoft BizTalk Server R2 还利用 WCF 作为通信技术。BizTalk 设计用于接收一种标准化格式的数据，然后将其转换为另一种格式。必须将消息传递到其中央消息框，在这里可以使用严格的映射，也可以通过使用其中一种 BizTalk 功能（如其工作流引擎）来转换消息。目前，BizTalk 可使用 WCF 业务线 (LOB) 适配器将消息传递到消息框。
Microsoft Silverlight 是一个用于创建可互操作的、丰富 Web 应用程序的平台，允许开发人员创建媒体密集的网站（如流视频）。从版本 2 开始，Silverlight 加入了 WCF 作为通信技术，以将 Silverlight 应用程序连接到 WCF 终结点。
Windows Server AppFabric 的承载功能 应用程序服务器是针对部署和管理使用 WCF 进行通信的应用程序专门生成的。承载功能 包括丰富的工具和配置选项，专门设计用于启用 WCF的应用程序。

 
Fundamental Windows Communication Foundation Concepts
WCF Fundamentals
WCF 是一个运行时和一组 API，用于创建在服务与客户端之间发送消息的系统。它使用相同的基础结构和 API 来创建应用程序，这些应用程序可与同一计算机系统上或驻留在另一家公司内并通过 Internet 访问的系统上的其他应用程序进行通信。
Messaging and Endpoints
WCF 建立在基于消息的通信这一概念基础之上，可以建模为消息（如 HTTP 请求或消息队列（也称为 MSMQ）消息）的任何内容都可以在编程模型中按照统一方式进行表示。这样，就可以在不同传输机制间提供一个统一的 API。
该模型对“客户端”（即启动/初始化通信的应用程序）和“服务”（即等待客户端与其进行通信并响应该通信的应用程序）加以区分。单个应用程序既可以充当客户端，也可以充当服务。For examples，see Duplex Services and Peer-to-Peer Networking.
消息在终结点之间发送。终结点是发送或接收消息（或执行这两种操作）的场所，它们定义消息交换所需要的所有信息。服务公开一个或多个应用程序终结点（以及零个或更多个基础结构终结点），而客户端生成一个与服务的其中一个终结点兼容的终结点。
“终结点”以基于标准的方式描述消息在哪里发送、消息应如何发送以及消息应具有的形式。服务可以将这些信息作为元数据加以公开，而客户端可以处理这些元数据以生成适当的 WCF 客户端和通信栈。
Communication Protocols
通信栈的一个必要元素是传输协议。可以使用常用传输协议（如 HTTP 和 TCP）通过 Intranet （内部网）和 Internet 发送消息。也可以使用其他支持与消息队列应用程序和对等网络网格上的节点进行通信的传输协议。使用 WCF 的内置扩展点可以添加更多传输机制。
通信堆栈中的另一个必要元素是指定如何将任意给定消息格式化的编码。WCF提供以下类型：
•	文本编码，一种可互操作的编码。
•	Message Transmission Optimization Mechanism 消息传输优化机制 (MTOM) 编码，该编码是一种可互操作的方法，用于高效地将非结构化二进制数据发送到服务或从服务接收这些数据。
•	用于实现高效传输的二进制编码。
使用 WCF 的内置扩展点可以添加更多编码机制（如压缩编码）。
Message Patterns
WCF 支持多种消息模式，包括请求-回复、单向和双工通信。不同传输协议支持不同的消息模式，因而会影响它们所支持的交互类型。WCF API 和运行库还能帮助您安全而可靠地发送消息。
WCF Terms
WCF 文档中使用的其他概念和术语包括：
•	消息
消息是一个独立的数据单元，它可能由几个部分组成，包括消息正文和消息头。
•	服务
服务是一个结构，它公开一个或多个终结点，其中每个终结点都公开一个或多个服务操作。
•	终结点
终结点是用来发送或接收消息（或同时执行这两种操作）的结构。终结点包括一个定义消息可以在哪里发送的位置（地址）、一个描述消息应如何发送的通信机制规范（绑定），以及对可以在该位置发送或接收（或同时执行这两种操作）的一组消息的定义（服务契约，用于描述可以发送哪些消息）。
WCF 服务作为一个终结点集合对外公开。
•	应用程序终结点
一个终结点，由应用程序公开并对应于该应用程序实现的服务契约。
•	基础结构终结点
一个终结点，由基础结构公开，以便实现与服务契约无关，但是帮助服务提供所需的功能。例如，服务可能拥有一个提供元数据信息的基础结构终结点。
•	地址
指定接收消息的位置。它以统一资源标识符 (URI) 的形式指定。URI 架构部分指定用于到达地址的传输机制，如 HTTP 和 TCP。URI 的层次结构部分包含一个唯一的位置，其格式取决于传输机制。
使用终结点地址可以为服务中的每个终结点创建唯一的终结点地址，或者在某些条件下在终结点之间共享一个地址。下面的示例演示了一个将 HTTPS 协议和一个非默认端口结合使用的地址：
HTTPS://cohowinery:8005/ServiceModelSamples/CalculatorService

•	绑定
绑定定义终结点与外界进行通信的方式。它由一组称为绑定元素的要素构造而成，这些元素“堆叠”在一起以形成通信基础结构。绑定最起码应定义传输协议（如 HTTP 或 TCP）和所使用的编码（如文本或二进制）。绑定可以包含指定详细信息（例如，用于保护消息的安全机制或终结点所使用的消息模式）的绑定元素。

 
•	绑定元素
绑定元素表示绑定的特定部分，如传输协议、编码、基础结构级协议（如 WS-ReliableMessaging）的实现以及通信堆栈的其他任何要素。
•	行为
行为控制服务、终结点、特定操作或客户端的各个运行时方面的要素。行为按照范围进行分组：常见行为在全局范围内影响所有终结点，服务行为仅影响与服务相关的方面，终结点行为仅影响与终结点相关的属性，操作级行为影响特定操作。例如，有一种服务行为是遏制，它指定当过多的消息可能超出服务的处理能力时，服务应该如何反应。另一方面，终结点行为仅控制与终结点相关的方面，如查找安全凭据的方式和位置。
•	系统提供的绑定
WCF 包含许多系统提供的绑定。这些绑定是针对特定方案进行优化的绑定元素的集合。例如，WSHttpBinding 是为了与实现各种 WS* 规范的服务进行互操作而专门设计的。通过仅提供那些可以正确应用于特定方案的选项，这些预定义的绑定可以节省时间。如果预定义的绑定不能满足您的要求，则可以创建您自己的自定义绑定。
•	配置与编码
可以通过代码编写、配置或将两者结合在一起对应用程序进行控制。配置的优点在于，它使非开发人员（如网络管理员）可以在代码编写完成后直接对客户端和服务参数进行设置，而不必重新进行编译。使用配置不仅可以设置值（如终结点地址），还可以通过添加终结点、绑定和行为来实施进一步的控制。通过代码编写，开发人员可以保持对服务或客户端的所有组件的严格控制，而且可以对通过配置完成的所有设置进行检查，并根据需要通过代码进行重写。
•	服务操作
服务操作是在服务的代码中定义的过程，用于实现某种操作的功能。此操作作为一个 WCF 客户端上的方法向客户端公开。该方法可以返回一个值，并可采用数量可选的参数，或是不采用任何参数且不返回任何响应。例如，一个实现简单的“Hello”的操作可以用作客户端存在通知，并可以开始一系列操作。
•	服务契约
服务契约将多个相关的操作联系在一起，组成单个功能单元。契约可以定义服务级设置，如服务的命名空间、对应的回调契约以及其他此类设置。在大多数情况下，契约的定义方法是用所选的编程语言创建一个接口，然后将 ServiceContractAttribute 属性应用于该接口。通过实现该接口，可生成实际的服务代码。
•	操作契约
操作契约定义参数并返回操作的类型。在创建定义服务契约的接口时，可以通过将 OperationContractAttribute 属性应用于契约中包含的每个方法定义来表示一个操作契约。可以将操作建模为采用单个消息作为参数并返回单个消息，或者建模为采用一组类型作为参数并返回一个类型。在后一种情况下，系统将确定需要为该操作交换的消息的格式。
•	消息契约
消息契约描述消息的格式。例如，它会声明消息元素应包含在消息头中还是包含在消息正文中，应该对消息的何种元素应用何种级别的安全性，等等。
 
•	错误契约
可以将错误契约与服务操作进行关联，以指示可能返回到调用方的错误。一个操作可以具有零个或多个与其相关联的错误。这些错误是在编程模型中作为异常建模的 SOAP 错误。
•	数据契约
服务使用的数据类型必须在元数据中进行描述，以使其他各方可以与该服务进行交互操作。数据类型可以在消息的任何部分使用（例如，作为参数或返回类型）。如果服务仅使用简单类型，则无需显式使用数据契约。
•	宿主
服务必须承载于某个进程中。“宿主”是控制服务的生存期的应用程序。服务可以是自承载的，也可以由现有的宿主进程进行管理。
•	自承载服务
自承载服务是在开发人员创建的进程应用程序中运行的服务。开发人员控制服务的生存期、设置服务的属性、打开服务（这会将服务设置为侦听模式）以及关闭服务。
•	宿主进程
宿主进程是专为承载服务而设计的应用程序。这些宿主进程包括 Internet 信息服务 (IIS)、Windows 激活服务 (WAS) 和 Windows 服务。在这些宿主方案中，由宿主控制服务的生存期。例如，使用 IIS 可以设置包含服务程序集和配置文件的虚拟目录。在收到消息时，IIS 将启动服务并控制服务的生存期。
•	实例化
每个服务都具有一个实例化模型。有三种实例化模型：“单个”，在这种模型中，由单个 CLR 对象为所有客户端提供服务；“每个调用”，在这种模型中，将创建一个新的 CLR 对象来处理每个客户端调用；“每个会话”，在这种模型中，将创建一组 CLR 对象，并且为每个独立的会话使用一个对象。实例化模型的选择取决于应用程序要求和服务的预期使用模式。
•	客户端应用程序
客户端应用程序是与一个或多个终结点交换消息的程序。客户端应用程序通过创建一个 WCF 客户端实例并调用该 WCF 客户端的方法来开始工作。需要注意的是，单个应用程序既可以充当客户端，也可以充当服务。
•	通道
通道是绑定元素的具体实现。绑定表示配置，而通道是与该配置相关联的实现。因此，每个绑定元素都有一个相关联的通道。通道堆叠在一起以形成绑定的具体实现：通道堆栈。
•	WCF 客户端
WCF 客户端是一个将服务操作作为方法公开的客户端应用程序构造（用您所选的 .NET Framework 编程语言编写，如 Visual Basic 或 Visual C#）。任何应用程序都可以承载 WCF 客户端，包括承载服务的应用程序。因此，可以创建一个包含其他服务的 WCF 客户端的服务。
通过使用 ServiceModel 元数据实用工具 (Svcutil.exe) 并使其指向正在运行的发布元数据的服务，可以自动生成 WCF 客户端。
 
•	元数据
服务的元数据描述服务的各种特征，外部实体需要了解这些特征以便与该服务进行通信。ServiceModel 元数据实用工具 (Svcutil.exe) 可以使用元数据生成 WCF 客户端以及客户端应用程序可用来与服务进行交互的伴随配置。
服务所公开的元数据包括 XML 架构文档（用于定义服务的数据契约）和 WSDL 文档（用于描述服务的方法）。
启用元数据后，WCF 通过检查服务及其终结点自动生成服务的元数据。若要发布服务的元数据，必须显式启用元数据行为。
•	安全性
WCF 中的安全性包括保密性（为防止窃听而进行的消息加密）、完整性（用于检测消息篡改行为的方法）、身份验证（用于验证服务器和客户端的方法）以及授权（资源访问控制）。通过利用现有安全机制（如 TLS over HTTP，也称为 HTTPS）或通过实现各种 WS-* 安全规范中的一个或多个规范，可以提供这些功能。
•	传输安全模式
传输安全模式指定由传输层机制（如 HTTPS）提供保密性、完整性和身份验证。在使用像 HTTPS 这样的传输协议时，此模式的优点在于性能出色，而且由于它在 Internet 上非常流行，因此很容易理解。其缺点在于，这种安全分别应用于通信路径中的每个跃点，这使得通信容易遭受“中间人”攻击。
•	消息安全模式
消息安全模式指定通过实现一个或多个安全规范来保证安全，如名为“Web Services Security: SOAP Message Security”（Web 服务安全：SOAP 消息安全）的规范。每个消息都包含必要的安全机制，用于在消息传输过程中保证安全，并使接收方能够检测到篡改和对消息进行解密。从这种意义上说，安全信息包装在每个消息中，从而提供了跨多个跃点的端到端安全。由于安全信息成为消息的一部分，因此还可以在消息中包含多种凭据（这些凭据称为“声明”）。这种方法还具有这样一个优点，即消息可以通过任意传输协议（包括在其起点和目标之间的多个传输协议）安全地传送。这种方法的缺点在于所使用的加密机制较为复杂，使性能受到影响。
•	使用消息凭据的传输安全模式
此模式指定使用传输层来提供消息的保密性、身份验证和完整性，并且每个消息都可以包含消息接收方所要求的多个凭据（声明）。
•	WS-*
一组不断增加的、在 WCF 中予以实现的 Web 服务 (WS) 规范（如 WS-Security、WS-ReliableMessaging 等）的简写。




Windows Communication Foundation Architecture
WCF Architecture
 

契约和说明
契约定义消息系统的各个方面。数据契约描述组成某一服务可创建或使用的每则消息的每个参数。消息参数由 XML 架构定义语言 (XSD) 文档定义，这使得任何理解 XML 的系统均可处理该文档。消息契约使用 SOAP 协议定义特定消息部分，当互操作性要求对消息的某些部分进行更精细的控制时，消息契约可实现这种控制。服务契约指定服务的实际方法签名，并以支持的编程语言之一（例如 Visual Basic 或 Visual C#）作为接口进行分发。
策略和绑定规定与某一服务进行通信所需的条件。例如，绑定必须（至少）指定所使用的传输（例如 HTTP 或 TCP）和编码。策略包括安全要求和其他条件，必须满足这些要求和条件才能与服务进行通信。
服务运行时
服务运行时层包含仅在服务实际运行期间发生的行为，即该服务的运行时行为。遏制行为控制处理的消息数，如果对服务的需求增长到预设限制，该消息数则会发生变化。错误行为指定服务出现内部错误时应采取的操作，例如控制传递给客户端的信息（信息过多会向恶意用户提供攻击的机会）。元数据行为控制是否以及如何向外部提供元数据。实例行为指定可运行的服务实例的数目（例如，singleton 指定只能用单一实例来处理所有消息）。通过事务行为，可以在失败时回滚已进行事务处理的操作。调度行为用于控制 WCF 基础结构处理消息的方式。
通过扩展性功能可以自定义运行时进程。例如，消息检查功能用于检查消息的各个部分，使用参数过滤功能可以根据作用于消息头（message header）的过滤来执行预设操作。
消息传递
消息传递层由通道组成。通道是以某种方式对消息进行处理（例如通过对消息进行身份验证）的组件。一组通道也称为“通道堆栈”。通道对消息和消息头进行操作。这与服务运行时层不同，服务运行时层主要涉及对消息正文内容的处理。
有两种类型的通道：传输通道和协议通道。
传输通道读取和写入来自网络（或外部的某些其他通信点）的消息。某些传输通道使用编码器来将消息（表示为 XML Infoset）转换为网络所使用的字节流的表示形式，或将字节流表示形式转换为消息。传输通道的示例包括 HTTP、命名管道、TCP 和 MSMQ。编码的示例包括 XML 和优化的二进制文件。
协议通道经常通过读取或写入其他头（additional headers）到消息的方式来实现消息处理协议。此类协议的示例包括 WS-Security 和 WS-Reliability。
消息传递层指明数据的可能格式和交换模式。WS-Security 是对在消息层启用安全性的 WS-Security 规范的实现。通过 WS-Reliable Messaging 通道可以保证消息的传递。编码器提供了大量的编码，可使用这些编码来满足消息的需要。HTTP 通道指定应使用超文本传输协议来传递消息。同理，TCP 通道指定 TCP 协议。事务流通道控制已经过事务处理的消息模式。通过命名管道通道可以进行进程间通信。使用 MSMQ 通道可以与 MSMQ 应用程序进行互操作。
承载和激活
服务的最终形式为程序。与其他程序类似，服务必须在可执行文件中运行。这称为“自承载”服务。
某些服务（如 IIS 或 Windows 激活服务 (WAS)）“被承载”，即在外部代理管理的可执行文件中运行。通过 WAS，可以在运行 WAS 的计算机上部署 WCF 应用程序时自动激活该应用程序。还可通过可执行文件（.exe 文件）的形式来手动运行服务。服务也可作为 Windows 服务自动运行。COM+ 组件也可作为 WCF 服务承载。
 
Getting Started Tutorial

服务公开一个或多个终结点，其中每个终结点都公开一项或多项服务操作。服务的终结点指定下列信息：服务所在的位置；一个绑定，其中包含描述客户端必须如何与服务进行通信的信息；一个契约，用于定义服务向其客户端提供的功能。
1.	How to: Define a Windows Communication Foundation Service Contract
创建 WCF 服务时，第一项任务是定义服务契约。服务契约指定服务支持的操作。可以将操作视为一个 Web 服务方法。通过定义 C++、C# 或 Visual Basic (VB) 接口可创建契约。接口中的每个方法都对应于特定的服务操作。每个接口都必须将 ServiceContractAttribute 应用于自身，而每个操作都必须将 OperationContractAttribute 特性应用于自身。如果接口中的一个方法具有 ServiceContractAttribute 特性而没有 OperationContractAttribute特性，则服务不公开该方法。
namespace GettingStartedLib
{
    [ServiceContract(Namespace = "http://Microsoft.ServiceModel.Samples")]
    public interface ICalculator
    {
        [OperationContract]
        double Add(double n1，double n2);
        [OperationContract]
        double Subtract(double n1，double n2);
        [OperationContract]
        double Multiply(double n1，double n2);
        [OperationContract]
        double Divide(double n1，double n2);
}
}  

本契约定义了一个在线计算器。注意，ICalculator 接口用 ServiceContractAttribute 特性标记。此特性定义用于消除契约名称的歧义的命名空间。每个计算器操作都用 OperationContractAttribute 特性标记。 
2.	How to: Implement a Windows Communication Foundation Service Contract
创建 WCF 应用程序的下一步是实现服务接口。这涉及到创建一个名为 CalculatorService 的类，该类实现用户定义的 ICalculator 接口。
public class CalculatorService : ICalculator
{
public double Add(double n1，double n2)
{
double result = n1 + n2;
Console.WriteLine("Received Add({0},{1})"，n1，n2);
// Code added to write output to the console window.
Console.WriteLine("Return: {0}"，result);
return result;
}
。。。。。。。。。
}


 
3.	How to: Host and Run a Basic Windows Communication Foundation Service
•	创建用于承载服务的控制台应用程序项目。
•	为服务创建服务主机。
•	启用元数据交换。
•	打开服务主机。

static void Main(string[] args)
{
// Step 1 Create a URI to serve as the base address.
Uri baseAddress = new Uri("http://localhost:8000/GettingStarted/");

// Step 2 Create a ServiceHost instance
ServiceHost selfHost = new ServiceHost(typeof(CalculatorService)，baseAddress);

try
{
// Step 3 Add a service endpoint.
selfHost.AddServiceEndpoint(typeof(ICalculator)，new WSHttpBinding()，"CalculatorService");

// Step 4 Enable metadata exchange.
ServiceMetadataBehavior smb = new ServiceMetadataBehavior();
smb.HttpGetEnabled = true;
selfHost.Description.Behaviors.Add(smb);

// Step 5 Start the service.
selfHost.Open();
Console.WriteLine("The service is ready.");
Console.WriteLine("Press <ENTER> to terminate service.");
Console.WriteLine();
Console.ReadLine();

// Close the ServiceHostBase to shutdown the service.
selfHost.Close();
}
catch (CommunicationException ce)
{
Console.WriteLine("An exception occurred: {0}"，ce.Message);
selfHost.Abort();
}
}
 
1.	 创建 Uri 的实例来保存服务的基址（base address）。服务由包含一个基址和可选的 URI 的 URL 来标识。基址的格式如下：:[transport]://[machine-name or domain][:optional port #]/[optional URI segment]。计算器服务的基址使用 HTTP 传输、本地主机、 端口 8000 和 URI 段"GettingStarted"
2.	创建ServicHost 类的实例来承载服务。构造函数接收两个参数，实现服务契约的类的类型和服务的基址。
3.	创建System.ServiceModel.ServiceEndpoint 实例。服务终结点由地址、绑定和服务契约组成。因此System.ServiceModel.ServiceEndpoint 构造函数接收服务契约接口类型、绑定和地址。服务契约是 ICalculator，在服务类型中定义和实现。在此示例中使用的绑定是 WSHttpBinding，是用于连接到符合 WS-＊规范的终结点的内置绑定。地址添加到基址以标识终结点。在此代码中指定的地址是"CalculatorService"，所以，终结点的完全限定地址是 “http://localhost:8000/GettingStarted/CalculatorService”。
使用 .NET Framework 4 或更高版本时，添加服务终结点是可选的。在这些版本中，如果在代码或配置中未添加任何终结点，则 WCF 为该服务实现的基址和契约的每个组合添加一个默认终结点。有关默认终结点的更多信息，请参见指定终结点地址。有关以下内容的详细信息默认终结点、绑定和行为的更多信息，请参见简化配置和 WCF 服务的简化配置。
4.	启用元数据交换。客户端将使用元数据交换生成将用于调用服务操作的代理。要启用元数据交换，创建ServiceMetadataBehavior 实例，将其 HttpGetEnabled 属性设置为 true，并将行为添加到 ServiceHost 实例的System.ServiceModel.ServiceHost.Behaviors 集合。
5.	打开 ServiceHost，以侦听传入消息。注意，代码等待用户按 Enter。如果不这样做应用程序将立即关闭，并且服务将关闭。另请注意，使用了 try/catch 块。在实例化 ServiceHost 后，所有其他代码放置在 try/catch 块中。有关 ServiceHost 引发的安全缓存异常的全部信息，请参见 避免出现与 Using 语句有关的问题
To verify the service is working
1.	在VS中运行控制台程序GettingStartedHost 。在 Windows Vista 以及之后操作系统上运行时，必须使用管理员特权运行服务。由于 Visual Studio 是使用管理员特权运行的，因此 GettingStartedHost 也是使用管理员特权运行的。也可以启动新的命令提示，使用管理员特权运行它，并在其中运行 service.exe。
2.	打开 Internet Explorer，并浏览到服务的调试页，网址为 http://localhost:8000/GettingStarted/CalculatorService。

4.	How to: Create a Windows Communication Foundation Client
本主题描述如何检索 WCF 服务中的元数据，以及如何使用这些元数据创建可以访问该服务的 WCF 代理。通过使用 Visual Studio 提供的添加服务引用功能完成此任务。此工具从服务的 MEX 终结点获取元数据，并以所选语言（默认情况下为 C#）为客户端代理生成托管源代码文件。除了创建客户端代理外，该工具还会为客户端创建或更新客户端的配置文件，以使客户端应用程序能够连接至其某个终结点上的服务。
Note
您还可以使用ServiceModel 元数据实用工具 (Svcutil.exe)工具生成代理类和配置，而不使用 Visual Studio 内的添加服务引用。
Warning
当在 Visual Studio 2012 中从某个类库项目调用 WCF 服务时，可以使用添加服务引用功能自动生成代理和关联的配置文件。该类库项目不会使用该配置文件。需要将生成的配置文件中的设置添加到将调用该类库的可执行 app.config 文件中。
客户端应用程序使用生成的代理类与服务通信。
1.	创建一个客户端程序GettingStartedClient。
2.	添加System.ServiceModel引用。
3.	运行服务的宿主程序：GettingStartedHost。然后给客户端程序添加一个服务的引用。
http://localhost:8000/GettingStarted/CalculatorService
使用 Visual Studio 添加服务的引用时，客户端GettingStartedClient 项目下的服务引用文件夹下将显示新项。如果使用ServiceModel 元数据实用工具 (Svcutil.exe) 工具将，将生成一个源代码文件和 app.config 文件。
也可将命令行工具ServiceModel 元数据实用工具 (Svcutil.exe) 与适当的开关一起使用以创建客户端代码。下面的示例生成服务的代码文件和配置文件。
svcutil.exe /language:cs /out:generatedProxy.cs /config:app.config http://localhost:8000/GettingStarted/CalculatorService


 
5.	How to: Configure a Basic Windows Communication Foundation Client
本主题讨论使用 Visual Studio 2012 的“添加服务引用”功能或ServiceModel 元数据实用工具 (Svcutil.exe) 生成的客户端配置文件。配置客户端包括指定客户端用于访问服务的终结点。每个终结点都有一个地址、一个绑定和一个契约，所有这些元素都必须在配置客户端的过程中指定。
To configure a Windows Communication Foundation client
1.	打开 GettingStartedClient 项目生成的配置文件 (App.config)。下面的示例显示了生成的配置文件。请在 <system.serviceModel><endpoint> 节下查找元素。
<?xml version="1.0" encoding="utf-8" ?>  
<configuration>  
    <startup>   
      <!-- specifies the version of WCF to use-->  
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5,Profile=Client" />  
    </startup>  
    <system.serviceModel>  
        <bindings>  
            <!-- Uses wsHttpBinding-->  
            <wsHttpBinding>  
                <binding name="WSHttpBinding_ICalculator" />  
            </wsHttpBinding>  
        </bindings>  
        <client>  
            <!-- specifies the endpoint to use when calling the service -->  
            <endpoint address="http://localhost:8000/ServiceModelSamples/Service/CalculatorService"  
                binding="wsHttpBinding" bindingConfiguration="WSHttpBinding_ICalculator"  
                contract="ServiceReference1.ICalculator" name="WSHttpBinding_ICalculator">  
                <identity>  
                    <userPrincipalName value="migree@redmond.corp.microsoft.com" />  
                </identity>  
            </endpoint>  
        </client>  
    </system.serviceModel>  
</configuration>   

此示例配置的终结点可供客户端在访问位于以下地址的服务时使用：http://localhost:8000/ServiceModelSamples/Service/CalculatorService
该终结点元素指定 ServiceReference1.ICalculator 服务约定用于 WCF 客户端和服务之间的通信。使用系统提供的< xref:System.ServiceModel.WsHttpBinding> 配置 WCF 通道。契约是使用 Visual Studio 中的“添加服务引用”生成的。本质上，它是在 GettingStartedLib 项目中定义的约定的一个副本。< xref:System.ServiceModel.WsHttpBinding>绑定指定 HTTP 作为传输协议，可互操作安全性以及其他配置详细信息。
 
6.	How to: Use a Windows Communication Foundation Client
在创建并配置了 Windows Communication Foundation (WCF) 代理后，就可以创建客户端实例，进而编译客户端应用程序并使用它与 WCF 服务进行通信。本主题描述实例化和使用 WCF 客户端的过程。此过程执行三项操作：
1.	实例化 WCF 客户端。
2.	从生成的代理调用服务操作。
3.	在完成操作调用后关闭客户端。
To use a Windows Communication Foundation client
static void Main(string[] args)
{
//Step 1: Create an instance of the WCF proxy.
CalculatorClient client = new CalculatorClient();

// Step 2: Call the service operations.
// Call the Add service operation.
double value1 = 100.00D;
double value2 = 15.99D;
double result = client.Add(value1，value2);
Console.WriteLine("Add({0},{1}) = {2}"，value1，value2，result);

      //Step 3: Closing the client gracefully closes the connection and cleans up resources.  
client.Close();  
}

 
Basic Programming Lifecycle
Windows Communication Foundation (WCF) 允许应用程序通信，无论它们时在相同的计算机上，分布在Internet上或者在不同的程序平台上。本主题概述了生成 WCF 应用程序所需的任务。
The Basic Tasks
要执行的基本任务依次为：
1.	定义服务契约。服务契约指定服务的签名、服务交换的数据和其他契约所要求的数据。有关详细信息，请参见 设计服务契约.
2.	实现契约。若要实现服务契约，请创建实现契约的类并指定运行时应具有的自定义行为。有关详细信息，请参见实现服务契约.
3.	通过指定终结点和其他行为的信息来配置服务。有关详细信息，请参见正在配置服务.
4.	承载服务。有关详细信息，请参见承载服务.
5.	生成客户端应用程序。有关详细信息，请参见生成客户端.
 
Designing and Implementing Services
本节向您演示如何定义和实现 WCF 契约。服务契约指定终结点与外界通信的内容。更具体地说，它是有关一组特定消息的声明，这些消息被组织成基本消息交换模式 (MEP)，如请求/答复、单向和双工。如果说服务契约是一组在逻辑上相关的消息交换，那么服务操作就是单个消息交换。例如，Hello 操作显然必须接受一条消息（以便调用方能够发出问候），并可能返回也可能不返回一条消息（具体取决于操作的礼节性）。
有关契约和其他核心 Windows Communication Foundation (WCF) 概念的更多信息，请参见Windows Communication Foundation 基础概念。本主题重点介绍对服务契约的理解。有关如何生成使用服务契约连接到服务的客户端的更多信息，请参见 WCF 客户端概述。
Overview
本主题为 WCF 服务的设计和实现提供高级概念性阐释。子主题提供有关具体设计和实现内容的更为详细的信息。在设计和实现 WCF 应用程序之前，建议您：
•	了解什么是服务契约、服务契约的工作原理以及如何创建服务契约。
•	了解运行时配置或宿主环境可能不支持的契约状态最低要求。

 
Service Contracts
服务契约指定以下内容：
•	契约公开的操作。
•	针对交换的消息所进行的各种操作的签名。
•	这些消息的数据类型。
•	操作的位置。
•	用于支持与服务成功通信的特定协议和序列化格式。
例如，采购订单契约可能具有一个 CreateOrder 操作，该操作接受订单信息类型输入并返回成功或失败信息，包括一个订单标识符。它还可能具有一个 GetOrderStatus 操作，该操作接受一个订单标识符并返回订单状态信息。此类服务契约需要指定：
1.	采购订单契约由 CreateOrder 和 GetOrderStatus 操作组成。
2.	这些操作指定了输入消息和输出消息。
3.	这些消息可以携带的数据。
4.	有关成功处理消息所必需的通信基础结构的分类声明。例如，这些详细信息包括建立成功通信是否需要安全以及需要哪些形式的安全。
为了将这种信息传达到许多平台（包括非 Microsoft 平台）上的其他应用程序，XML 服务契约以标准 XML 格式公开地表示，例如 Web Services Description Language (WSDL)（Web 服务描述语言 (WSDL)）和 XML Schema (XSD)（XML 架构 (XSD)）以及其他格式。许多平台的开发人员都可以使用此公共契约信息创建可与该服务通信的应用程序，既因为开发人员理解规范的语言，又因为这些语言通过描述服务支持的公共形式、格式和协议来支持互操作。有关 WCF 如何处理这类信息的更多信息，请参见元数据。
契约可以用多种方式进行表示，虽然 WSDL 和 XSD 语言非常适合以易于理解的方式描述服务，但这些语言很难直接使用，它们仅用于描述服务，而不能描述服务契约的实现。因此，WCF 应用程序使用托管属性、接口和类来定义服务的结构并实现该服务。
当客户端或其他服务实施者需要时，可以以元数据（WSDL 和 XSD）的形式导出所得到的在托管类型中定义的契约。结果是，可以得到一个简单的编程模型，可以使用公共元数据向任何客户端应用程序描述该模型。基础 SOAP 消息的详细信息、传输和安全相关信息等可以留给 WCF 处理，它可以在服务契约类型系统和 XML 类型系统之间自动执行必要的转换。
有关设计契约的更多信息，请参见设计服务契约。有关实现契约的更多信息，请参见实现服务契约。
 
面向消息Messages Up Front and Center
如果您习惯于远程过程调用 (RPC) 样式的方法签名（其请求功能的标准形式为向某一方法传递参数，然后从对象或其他类型的代码接收返回值），则使用托管接口、类和方法模拟服务操作。例如，使用托管语言（如 Visual Basic 和 C++ COM）的程序员可以运用 RPC 样式方法（不管是使用对象还是接口）方面的知识来创建 WCF 服务契约，而不会遇到 RPC 样式分布式对象系统中固有的问题。面向服务的优势是可以实现松耦合、面向消息的编程，同时保持轻松熟悉的 RPC 编程体验。
许多程序员感觉使用面向消息的应用程序编程接口更舒服，例如，像 Microsoft MSMQ 这样的消息队列、.NET Framework 中的 System.Messaging 命名空间或在 HTTP 请求中发送非结构化 XML。有关在消息级别编程的更多信息，请参见使用消息约定、服务通道级编程和与 POX 应用程序的互操作性。
了解要求的层次结构Understanding the Hierarchy of Requirements
服务契约对操作进行分组，指定消息交换模式、消息类型和消息携带的数据类型，并指示为了支持该契约而必须具有的运行时行为和实现的类别（例如，可能要求对消息进行加密和签名）。服务契约本身并未明确指定如何满足这些要求，而只是指定这些要求必须得到满足。加密类型或消息的签名方式取决于相容服务的实现和配置。
请注意，为了添加行为，对服务契约的实现和运行时的配置有要求。为了公开某一服务以供使用而必须满足的这组要求建立于前一组要求之上。如果契约对实现提出要求，那么实现可能会对配置和绑定提出更多的要求，以便使服务能够运行。最后，主机应用程序还必须支持服务配置和绑定所添加的任何要求。
在设计、实现、配置和承载 Windows Communication Foundation (WCF) 服务应用程序时必须要记住这一添加要求的过程。例如，契约可能会指定需要支持某一会话。如果是这样，您必须配置绑定以支持该契约性要求，否则服务实现将无法正常工作。或者，如果您的服务要求 Windows 集成身份验证并寄宿在 Internet 信息服务 (IIS) 中，则服务所在的 Web 应用程序必须打开 Windows 集成身份验证并关闭匿名支持。有关不同服务主机应用程序类型的功能和影响的更多信息，请参见承载服务。
 
Designing Service Contracts
Creating a Service Contract
服务公开操作的数量。在 Windows Communication Foundation (WCF) 应用程序中，通过创建一个方法并使用 OperationContractAttribute 属性对其进行标记来定义操作。然后，若要创建服务契约，需要将操作组合到一起，具体方法是在使用 ServiceContractAttribute 属性标记的接口中声明这些操作，或在使用同一属性进行标记的类中定义它们。（有关基本示例，请参见如何：定义 Windows Communication Foundation 服务契约。）
任何不具有 OperationContractAttribute 属性的方法都不是服务操作，并且不能公开供 WCF 服务的客户端使用。
本主题介绍设计服务契约时的以下决策要点：
•	是否使用类或接口。
•	如何指定要交换的数据类型。
•	您可以使用的交换模式类型。
•	是否可以将显式安全要求作为契约的一部分。
•	对操作输入和输出的限制。
Classes or Interfaces
类和接口都表示一组功能，因此，二者都可用于定义 WCF 服务契约。但是，建议您使用接口，因为接口可以直接对服务契约建模。如果不经过实现，接口的作用只是根据特定签名对一组方法进行定义。如果实现服务契约接口，即可实现 WCF 服务。
服务契约接口具有托管接口的所有优点：
•	服务契约接口可以扩展任何数量的其他服务契约接口。
•	一个类可以通过实现服务契约接口来实现任意数量的服务契约。
•	您可以通过更改接口实现来修改服务契约的实现，而让服务契约保持不变。
•	您可以通过实现旧接口和新接口来确定服务的版本。老客户端连接到原始版本，而新客户端则可以连接到较新的版本。

 说明
从其他服务契约接口中继承时，不能重写操作属性，例如名称或命名空间。如果试图执行该操作，应在当前服务契约中创建新操作。
有关以下内容的示例使用接口创建服务契约的示例，请参见如何：使用契约接口创建服务。
不过，您可以使用类来定义服务契约，并同时实现该契约。可以通过直接向类和类上的方法分别应用 ServiceContractAttribute 和 OperationContractAttribute 来创建服务，这种方法的优点是快速且简便。缺点是托管类不支持多个继承，因此，一次只能实现一个服务契约。此外，对类或方法签名的任何修改都将修改该服务的公开契约，这可以防止未进行修改的客户端使用您的服务。有关详细信息，请参见实现服务契约.
有关使用类创建服务契约同时实现该契约的示例，请参见如何：使用类创建 Windows Communication Foundation 约定。
Parameters and Return Values
每个操作都有一个返回值和一个参数，即使它们为 void。您可以使用局部方法将对对象的引用从一个对象传递到另一个对象，但与局部方法不同的是，服务操作不会传递对象的引用，它们传递的只是对象的副本。
这一点很重要，这是因为参数或返回值中使用的每个类型都必须是可序列化的，换言之，该类型的对象必须能够转换为字节流，并能够从字节流转换为对象。
默认情况下，基元类型(Primitive types)是可序列化的，.NET Framework 中的很多类型都是可序列化的。

 说明
操作签名中的参数名称值是契约的一部分且区分大小写。如果要在本地使用相同的参数名称，但是要在已发布的元数据中修改名称，请参见System.ServiceModel.MessageParameterAttribute。

 
Data Contracts
面向服务的应用程序（例如 Windows Communication Foundation (WCF) 应用程序）设计为与 Microsoft 平台和非 Microsoft 平台上的最大可能数量的客户端应用程序进行互操作。为了获得最大可能的互操作性，建议您使用 DataContractAttribute 和 DataMemberAttribute 属性对您的类型进行标记，以创建数据契约。数据契约是服务契约的一部分，用于描述您的服务操作交换的数据。
数据契约是可选的样式契约：除非您显式应用数据契约属性，否则不会序列化任何类型或数据成员。数据契约与托管代码的访问范围无关：可以对私有数据成员进行序列化，并将其发送到其他位置，以便可以公开访问它们。（有关数据契约的基本示例，请参见如何：创建类或结构的基本数据契约）WCF 处理用于 启用操作的功能 的基础 SOAP 消息的定义，并处理数据类型到消息正文的序列化和从消息正文进行的反序列化。只要数据类型可序列化，您就无需在设计操作时考虑基础消息交换结构。
尽管典型的 WCF 应用程序使用 DataContractAttribute 和 DataMemberAttribute 属性来创建用于操作的数据契约，您仍可以使用其他序列化机制。
标准 ISerializable，SerializableAttribute 和 IXmlSerializable 机制都可用于处理数据类型到基础 SOAP 消息的序列化，这些消息可将数据类型从一个应用程序带到另一个应用程序。如果您的数据类型需要特别支持，您可以采用多个序列化策略。有关以下内容的详细信息 中的数据类型的序列化的选择 WCF 的应用程序，请参见 在服务契约中指定数据传输。

 
Mapping Parameters and Return Values to Message Exchanges
除了应用程序支持特定标准安全、事务和与会话相关的功能时所需的数据之外，对应用程序数据进行往返传输的 SOAP 消息的基础交换还支持服务操作。因此，服务操作的签名指定特定的基础消息交换模式 (MEP)，该模式可以支持操作所需的数据传输和功能。您可以在 WCF 编程模型中指定三种模式：请求/答复、单向和双工消息模式。
请求/答复
通过请求/答复模式，请求发送方（客户端应用程序）将接收与请求相关的答复。这是默认的 MEP，因为它既支持将一个或多个参数传入操作，同时一个返回值可以被传回给调用方。例如，下面的 C# 代码示例演示一个基本的服务操作，即先接收一个字符串，再返回一个字符串。
[OperationContractAttribute]
string Hello(string greeting);

此操作签名指示基础消息交换的形式。如果不存在关联，则 WCF 无法确定返回值所期望的操作。
请注意，除非指定其他基础消息模式，否则，即使服务操作返回 void，也属于请求/答复消息交换。操作的结果是：除非客户端异步调用操作，否则客户端将停止处理，直到收到返回消息，即使该消息正常情况下为空时也是如此。下面的 C# 代码示例演示的操作在客户端收到空的响应消息后才返回。
[OperationContractAttribute]
void Hello(string greeting);

如果执行操作需要很长的时间，则上面的示例会降低客户端性能和响应能力，但是，即使在请求/答复操作返回 void 时，这种操作仍有优势。最明显的优势在于，响应消息中可返回 SOAP 错误，这表明可能在通信或处理中发生了一些与服务有关的错误状况。在服务契约中指定的 SOAP 错误将作为 FaultException<TDetail> 对象传递到客户端应用程序，其中类型参数是在服务契约中指定的类型。这使得WCF 服务有关的错误条件能方便的通知客户端。有关以下内容的详细信息 异常，SOAP 错误和错误处理，请参见 在契约和服务中指定和处理错误。若要查看请求/答复服务及客户端的示例，请参见如何：创建请求-答复契约。有关以下内容的详细信息请求-答复模式问题的更多信息，请参见请求-答复服务。
 
单向
如果 WCF 服务应用程序的客户端不必等待操作完成，并且不处理 SOAP 错误，则该操作可以指定单向消息模式。单向操作是客户端调用操作并在 WCF 将消息写入网络后继续进行处理的操作。通常这意味着，除非在出站消息中发送的数据极其庞大，否则客户端几乎立即继续运行（除非发送数据时出错）。此种类型的消息交换模式支持从客户端到服务应用程序的类似于事件的行为。
发送一条消息而未接收任何消息的消息交换无法支持指定非 void 的返回值的服务操作；在这种情况下，将引发一个InvalidOperationException 异常。
没有返回消息还意味着可能没有SOAP失败返回，来指示在处理过程或通信过程中的任何错误。（操作是单向操作而要求双工消息交换模式时，会产生通信错误信息。）
若要为返回 void 的操作指定单向消息交换，请将 IsOneWay 属性设置为 true，如下面的 C# 代码示例所示。
[OperationContractAttribute(IsOneWay=true)]
void Hello(string greeting);
 
此方法与前面的请求/答复示例相同，但是，将 IsOneWay 属性设置为 true 意味着尽管方法相同，服务操作也不会发送返回消息，而客户端将在出站消息抵达通道层时立即返回。有关示例，请参见如何：创建单向契约。有关以下内容的详细信息单向模式的更多信息，请参见单向服务。
 
双工
双工模式的特点是，无论使用单向消息发送还是请求/答复消息发送方式，服务和客户端均能够独立地向对方发送消息。对于必须直接与客户端通信或向消息交换的任意一方提供异步体验（包括类似于事件的行为）的服务来说，这种双向通信形式非常有用。
由于存在与客户端通信的附加机制，双向模式比请求/答复或单向模式要略为复杂。
若要设计双工契约，还必须设计回调契约，并将该回调契约的类型分配给标记服务契约的 ServiceContractAttribute 属性 (Attribute) 的 CallbackContract 属性 (Property)。
若要实现双工模式，您必须创建第二个接口，该接口包含在客户端调用的方法声明。
有关以下内容的示例创建服务以及访问该服务的客户端的示例，请参见如何：创建双工契约和如何：使用双工契约访问服务。有关可正常运行的示例，请参见双工。有关以下内容的详细信息使用双工契约的问题，请参见双工服务。

 小心
当服务接收双工消息时，它会在该传入消息中查找 ReplyTo 元素，以确定要发送答复的位置。如果用于接收消息的通道不安全，则不受信任的客户端可能使用目标计算机的 ReplyTo 发送恶意消息，从而导致该目标计算机发生拒绝服务 (DOS)。

 
Out 和 Ref 参数
大部分情况下，您可以使用 in 参数、out 和 ref 参数。由于 out 和 ref 参数都指示数据是从操作返回的，类似如下的操作签名会指定需要请求/答复操作，即使操作签名返回 void 也是如此。

[ServiceContract]
public interface IMyContract
{
  [OperationContract]
  void PopulateData(ref CustomDataType data);
}

唯一的例外是当您的签名具有特定结构时。例如，只有当用于声明操作的方法返回 void 时，才能使用 NetMsmqBinding 绑定与客户端通信；不能有任何输出值，无论它是返回值、ref，还是 out 参数。
此外，使用 out 或 ref 参数要求操作具有基础响应消息，才可以将已修改的对象传回。如果操作是单向操作，则将在运行时引发InvalidOperationException 异常。
 
指定契约上的消息保护级别
设计契约时，还必须确定实现您的契约的服务的消息保护级别。仅当消息安全应用于契约终结点中的绑定时，才有必要这么做。如果绑定将安全关闭（也就是说，如果系统提供的绑定将 System.ServiceModel.SecurityMode 设置为值 SecurityMode.None），则不必确定契约的消息保护级别。大部分情况下，系统提供的绑定应用的是消息级别的安全，可提供充分的保护级别，您不必考虑每个操作或每条消息的保护级别。
保护级别是一个值，它指定了支持服务的消息（或消息的部分）是进行签名、签名并加密，还是未经签名或加密即发送。可以在以下多个范围设置保护级别：服务级别、针对特定操作、针对该操作内的消息或消息部分。在一个范围设置的值会成为比该范围小的范围的默认值（除非显式重写该值）。如果绑定配置无法提供契约中要求的最小保护级别，则将引发异常。如果未在契约上显式设置保护级别值，并且绑定具有消息安全，则绑定配置将控制所有消息的保护级别。这是默认行为。
 	重要事项

确定是否将契约的各种范围显式设置为小于 ProtectionLevel.EncryptAndSign 的完全保护级别的过程，通常就是牺牲部分程度的安全性来换取改善性能的过程。在这种情况下，您的决策必须围绕您的操作以及它们所交换的数据值进行。有关详细信息，请参见保证服务的安全.
例如，下面的代码示例不会在契约上设置 ProtectionLevel 或 ProtectionLevel 属性。

[ServiceContract]
public interface ISampleService
{
  [OperationContractAttribute]
  public string GetString();

  [OperationContractAttribute]
  public int GetInt();  
}

当在一个使用默认的 WSHttpBinding（其默认的 System.ServiceModel.SecurityMode 是 Message）的终结点中与一个 ISampleService 的实现交互时，将对所有消息加密并签名，因为这是默认的保护级别。但是，当 ISampleService 服务与默认 BasicHttpBinding（其默认的 SecurityMode 是 None）一起使用时，所有消息都将以文本的形式发送，这是因为此绑定没有安全性，因此将忽略保护级别（也就是说，不会对消息加密和签名）。如果 SecurityMode 更改为 Message，则将对这些消息加密并签名（因为它现在将成为绑定的默认保护级别）。
如果要显式指定或调整契约的保护要求，请将 ProtectionLevel 属性（或较小范围的任意 ProtectionLevel 属性）设置为您的服务契约所要求的级别。在这种情况下，使用显式设置要求绑定在所用的最小范围内支持该设置。例如，下面的代码示例为 GetGuid 操作显式指定一个 ProtectionLevel 值。
[ServiceContract]
public interface IExplicitProtectionLevelSampleService
{
  [OperationContractAttribute]
  public string GetString();

  [OperationContractAttribute(ProtectionLevel=ProtectionLevel.None)]
  public int GetInt();  
  [OperationContractAttribute(ProtectionLevel=ProtectionLevel.EncryptAndSign)]
  public int GetGuid();  
}

实现此 IExplicitProtectionLevelSampleService 契约并且使用默认 WSHttpBinding（其默认的 System.ServiceModel.SecurityMode 是Message）的终结点的服务具有以下行为：
•	对 GetString 操作消息加密并签名。
•	GetInt 操作消息以未加密且未签名文本（即纯文本）的形式发送。
•	GetGuid 操作 System.Guid 将在一条已加密且签名的消息中返回。

有关以下内容的详细信息保护级别以及如何使用保护级别的更多信息，请参见了解保护级别。有关以下内容的详细信息安全的更多信息，请参见保证服务的安全。

其他操作签名要求
某些应用程序功能要求特定种类的操作签名。例如，NetMsmqBinding 绑定支持持久性服务和客户端，即应用程序可以在通信期间重新启动，并在其停止的位置处拾取，不会遗漏任何消息。(有关详细信息，请参见Windows Communication Foundation 中的队列.)但是，持久性操作只能接受一个 in 参数，并且没有返回值。
另一个示例是在操作中使用 Stream 类型。由于 Stream 参数包括整个消息正文，如果输入或输出（也就是 ref 参数、out 参数或返回值）的类型为 Stream，则它必须是在操作中指定的唯一输入或输出。此外，参数或返回类型必须是 Stream，System.ServiceModel.Channels.Message或 System.Xml.Serialization.IXmlSerializable。有关以下内容的详细信息流的更多信息，请参见大型数据和流。

名称、命名空间和模糊处理
在将契约转换为 WSDL 以及创建和发送契约消息时，契约与操作的定义中的 .NET 类型的名称和命名空间意义重大。因此，强烈建议使用所有支持契约属性 (Attribute)（如 ServiceContractAttribute、OperationContractAttribute、DataContractAttribute、DataMemberAttribute 和其他契约属性 (Attribute)）的 Name 和 Namespace 属性 (Property) 显式设置服务契约名称和命名空间。
这样做的一个原因在于，如果未显式设置名称和命名空间，则在程序集上使用 IL 模糊处理时会改变契约类型名称和命名空间，并产生已修改的 WSDL 以及通常会失败的网络交换。如果未显式设置契约名称和命名空间，但确实想使用模糊处理，请使用 ObfuscationAttribute 和ObfuscateAssemblyAttribute 属性，以防止修改契约类型名称和命名空间。
 
Specifying and Handling Faults in Contracts and Services
Windows Communication Foundation (WCF) 应用程序通过以下方式来处理错误情况：将托管异常对象映射到 SOAP 错误对象，并将 SOAP 错误对象映射到托管异常对象。本节中的主题讨论如何设计契约以将错误条件作为自定义 SOAP 错误公开、如何作为服务实现的一部分返回这些错误，以及客户端如何捕捉这些错误。
错误处理概述
在所有托管应用程序中，处理错误由 Exception 对象表示。在基于 SOAP 的应用程序（如 WCF 应用程序）中，服务方法使用 SOAP 错误消息来传递处理错误信息。SOAP 错误是消息类型，它包括在服务操作的元数据中，因此会创建一个错误契约，客户端可使用该契约来使操作更加可靠或更具交互性。此外，由于 SOAP 错误以 XML 形式暴露给客户端，这是一种任何 SOAP 平台上的客户端都可以使用的具有极好的互操作性的类型系统，可增加 WCF 应用程序的适用范围。
由于 WCF 应用程序在两种类型的错误系统下都可运行，因此发送到客户端的任何托管异常信息都必须在服务上从异常转换为 SOAP 错误，并在 WCF 客户端中从 SOAP 错误转换为错误异常。对于双工客户端，客户端契约还可以将 SOAP 错误发送回服务。在任一种情况下，您都可以使用默认的服务异常行为，或者可以显式控制是否（以及如何）将异常映射到错误消息。
可以发送两种类型的 SOAP 错误：已声明的和未声明的。已声明的 SOAP 错误是指其中的某个操作具有System.ServiceModel.FaultContractAttribute 属性（用于指定自定义 SOAP 错误类型）的错误。未声明的 SOAP 错误是在操作的契约中没有指定的错误。
强烈建议服务操作使用 FaultContractAttribute 属性来声明其错误，以正式指定在正常操作过程中客户端应该可以接收的所有 SOAP 错误。此外，还建议在 SOAP 错误中仅返回客户端必须了解的信息，以将信息泄露的风险降至最低。
通常，服务（以及双工客户端）使用下列步骤将错误处理成功地集成到其应用程序中：
•	将异常条件映射到自定义 SOAP 错误。
•	客户端和服务将 SOAP 错误作为异常进行发送和接收。
此外，WCF 客户端和服务可以使用未声明的 SOAP 错误来进行调试，还可以扩展默认的错误行为。下面的部分讨论这些任务和概念。
将异常映射到 SOAP 错误
创建用于处理错误条件的操作的第一步是：决定在什么条件下应向客户端应用程序通知有关错误的信息。某些操作具有特定于其功能的错误条件。例如，PurchaseOrder 操作可能会向不再允许其发起采购订单的用户返回特定信息。在其他情况下（如 Calculator 服务），一个更宽泛的 MathFault SOAP 错误也许可以描述整个服务内的所有错误条件。在标识服务客户端的错误条件之后，可以构造一个自定义 SOAP 错误，并可以将操作标记为在出现相应的 SOAP 错误条件时返回该 SOAP 错误。
有关以下内容的详细信息 开发服务或客户端的这个步骤的更多信息，请参见定义和指定错误。
客户端和服务将 SOAP 错误作为异常进行处理
在 WCF 应用程序中成功进行错误处理的第一步是：标识操作错误条件，定义自定义 SOAP 错误，并将这些操作标记为返回这些错误。下一步是正确实现这些错误的发送和接收。通常，服务会发送错误以通知客户端应用程序有关错误条件的情况，但是双工客户端也可以向服务发送 SOAP 错误。
有关详细信息，请参见发送和接收错误.
未声明的 SOAP 错误和调试
已声明的 SOAP 错误对于生成可靠的并可互操作的分布式应用程序非常有用。但在某些情况下，服务（或双工客户端）发送未声明的 SOAP 错误（即在相应操作的 Web 服务描述语言 (WSDL) 中未提及的错误）也很有用。例如，在开发服务时可能会出现意外情况，此时就可以将相关信息发送回客户端以方便调试。此外，可以将 ServiceBehaviorAttribute.IncludeExceptionDetailInFaults 属性或 ServiceDebugBehavior.IncludeExceptionDetailInFaults 属性设置为 true，以允许 WCF 客户端获取有关内部服务操作异常的信息。发送和接收错误中介绍了如何发送各个错误和设置调试行为属性。
 重要事项
因为托管异常可以公开内部应用程序信息，所以将 ServiceBehaviorAttribute.IncludeExceptionDetailInFaults 或 ServiceDebugBehavior.IncludeExceptionDetailInFaults 设置为 true 可以允许 WCF 客户端获得有关内部服务操作异常的信息，包括个人身份信息或其他敏感信息。
因此，建议将 ServiceBehaviorAttribute.IncludeExceptionDetailInFaults 或 ServiceDebugBehavior.IncludeExceptionDetailInFaults 设置为 true 仅用作一种临时调试应用程序的方法。此外，以这种方式返回未处理的托管异常的方法的 WSDL 并不包含类型为 ExceptionDetail 的 FaultException<TDetail> 的契约。客户端必须预见到发生未知 SOAP 错误（作为 System.ServiceModel.FaultException 对象返回到 WCF 客户端）的可能性，以便正确获取调试信息。
使用 IErrorHandler 自定义错误处理
如果对于自定义在发生应用程序级别的异常时发送给客户端的响应消息有特殊要求，或者对于在返回响应消息之后执行某些自定义处理有特殊的要求，请实现 System.ServiceModel.Dispatcher.IErrorHandler 接口。
错误的序列化问题
在反序列化错误契约时，WCF 首先尝试将 SOAP 消息中的错误契约名称与错误契约类型相匹配。如果找不到精确匹配项，它将按字母顺序在可用错误契约列表中搜索兼容类型。如果两个错误契约是兼容类型（例如，一个是另一个的子类），则可能会使用错误类型对错误进行反序列化。仅当错误契约未指定名称、命名空间和操作时，才会发生此状况。若要防止此问题发生，则通过指定名称、命名空间和操作特性来始终完全限定错误契约。此外，如果您定义了许多派生自共享基类的相关错误契约，请确保使用 [DataMember(IsRequired=true)] 标记所有新成员。有关此 IsRequired 特性的更多信息，请参见 DataMemberAttribute。这将防止基类成为兼容类型，并强制将错误反序列化为正确的派生类型。

 
Defining and Specifying Faults
SOAP 错误可将错误情况信息从服务传达到客户端，在双工情况下，还可以以互操作方式从客户端传达到服务。此主题讨论何时并且如何自定义错误内容并指定可以返回错误的操作。有关以下内容的详细信息服务或双工客户端如何发送这些错误，以及客户端或服务应用程序如何处理这些错误的更多信息，请参见发送和接收错误。有关 Windows Communication Foundation (WCF) 应用程序中的错误处理的概述，请参见在契约和服务中指定和处理错误。
概述
声明的 SOAP 错误是指其中的某个操作具有 System.ServiceModel.FaultContractAttribute 的错误，该属性指定自定义 SOAP 错误类型。未声明的 SOAP 错误是指那些未在相应操作的契约中指定的错误。本主题帮助您识别这些错误情况并为您的服务创建一个错误契约，当收到自定义 SOAP 错误时，客户端可以用它正确地处理这些错误情况。基本任务依次为：  
1.	定义服务的客户端应该知道的错误情况。
2.	为这些错误情况定义 SOAP 错误的自定义内容。
3.	标记您的操作，以便以 WSDL 向客户端公开这些操作引发的特定 SOAP 错误。

定义客户端应该知道的错误情况
SOAP 错误是公开描述的、传达特定操作的错误信息的消息。由于它们是同其他操作消息一起以 WSDL 描述的，因此客户端应该知道它们且希望在调用某个操作时处理这样的错误。但由于 WCF 服务是用托管代码编写的，因此当决定将托管代码中的哪些错误情况转换到错误中去并返回到客户端时，可以从您与某个客户端的正式错误会话中区分服务中的错误情况和 Bug。
例如，下面的代码示例演示一个采用两个整数并返回另一个整数的操作。这里可引发若干个异常，因此设计错误契约时，必须确定哪些是客户端最重要的错误情况。在这种情况下，服务应该发现 System.DivideByZeroException 异常。
[ServiceContract]  
public class CalculatorService  
{  
    [OperationContract]   
    int Divide(int a，int b)  
    {  
      if (b==0) throw new Exception("Division by zero!");  
      return a/b;  
    }  
}
在上面的示例中，该操作可返回一个特定的除以零的自定义 SOAP 错误、可返回一个特定于数学运算但包含特定的除以零信息的自定义错误、可为若干个不同错误情况返回多个错误，或根本不返回 SOAP 错误。
定义错误情况的内容
将某个错误情况标识为可有效地返回一个自定义 SOAP 错误后，下一步是定义该错误的内容并确保内容结构可以被序列化。上面的代码示例演示的是特定于 Divide 运算的一个错误，如果 Calculator 服务上还存在其他运算，则单个自定义 SOAP 错误可通知客户端所有计算器错误情况，包括Divide。下面的代码示例演示如何创建一个自定义 SOAP 错误 MathFault，它可以报告使用所有数学运算（包括 Divide）时产生的错误。当该类可以指定一个操作（Operation 属性）和一个描述问题的值（ProblemType 属性）时，该类和这些属性必须被序列化以便以自定义 SOAP 错误的形式传输到客户端。因此，使用 System.Runtime.Serialization.DataContractAttribute 和System.Runtime.Serialization.DataMemberAttribute 属性 (Attribute)，以使该类型及其属性 (Property) 可序列化和尽可能可互操作。
// Define a math fault data contract
[DataContract(Namespace="http://Microsoft.ServiceModel.Samples")]
public class MathFault
{    
    private string operation;
    private string problemType;

    [DataMember]
    public string Operation
    {
        get { return operation; }
        set { operation = value; }
    }

    [DataMember]        
    public string ProblemType
    {
        get { return problemType; }
        set { problemType = value; }
    }
}

 
标记操作以建立错误契约
定义了一个将作为自定义 SOAP 错误的一部分返回的可序列化数据结构后，最后一步是将操作契约标记为引发该类型的一个 SOAP 错误。为此，可以使用 System.ServiceModel.FaultContractAttribute 属性并传递构造的自定义数据类型的类型。下面的代码示例演示如何使用FaultContractAttribute 属性将 Divide 运算指定为可以返回一个 MathFault 类型的 SOAP 错误。现在也可以将其他基于数学的运算指定为可以返回 MathFault。

[OperationContract]
[FaultContract(typeof(MathFault))]
int Divide(int n1，int n2);
 
可以将某个操作指定为返回一个以上的自定义错误，方法为使用一个以上的 FaultContractAttribute 属性标记该操作。
下一步是在操作实现中实现错误契约，详见主题发送和接收错误。
SOAP、WSDL 和互操作性的注意事项
在某些情况下，特别是与其他平台进行互操作时，控制错误在 SOAP 消息中的显示方式或在 WSDL 元数据中对它的描述方式可能会十分重要。
FaultContractAttribute 属性 (Attribute) 有一个 Name 属性 (Property)，可以控制在元数据中为该错误生成的 WSDL 错误元素名称。
根据 SOAP 标准，一个错误可有一个 Action、一个 Code，以及一个 Reason。Action 受 Action 属性控制。Code 属性和 Reason 属性是 System.ServiceModel.FaultException 类的两个属性，该类是泛型 System.ServiceModel.FaultException<TDetail> 的父类。Code 属性包含一个 SubCode 成员。
在访问生成错误的非服务时，存在某些限制。WCF 只支持具有符合架构描述且与数据契约兼容的详细信息类型的错误。例如，如上所述，WCF 不支持在其详细信息类型中使用 XML 属性的错误，或在详细信息部分有一个以上顶级元素的错误。
 
How to: Declare Faults in Service Contracts
在托管代码中，出现错误条件时引发异常。但是，在 Windows Communication Foundation (WCF) 应用程序中，通过在服务契约中声明 SOAP 错误可以使服务契约指定向客户端返回哪些错误信息。有关异常与错误之间的关系的概述，请参见在契约和服务中指定和处理错误。
创建指定 SOAP 错误的服务契约

1.	创建至少包含一个操作的服务契约。有关示例，请参见如何：定义 Windows Communication Foundation 服务契约。
2.	选择可以指定希望向客户端通知的错误条件的操作。若要决定哪些错误条件有必要向客户端返回 SOAP 错误，请参见在契约和服务中指定和处理错误。
3.	为所选操作应用 System.ServiceModel.FaultContractAttribute 并向构造函数传递可序列化错误类型。有关创建和使用可序列化类型的详细信息，请参见在服务契约中指定数据传输。下面的示例演示如何指定 SampleMethod 操作可以产生 GreetingFault。
[OperationContract]
[FaultContractAttribute(
  typeof(GreetingFault),
  Action="http://www.contoso.com/GreetingFault",
  ProtectionLevel=ProtectionLevel.EncryptAndSign
  )]
string SampleMethod(string msg);

4.	为向客户端传达错误条件的契约中的所有操作重复步骤 2 和步骤 3。
实现返回指定 SOAP 错误的操作
操作指定可以返回特定 SOAP 错误（例如在前面的过程中）来向调用应用程序传达错误条件后，下一步就是实现该指定。
在操作中引发指定的 SOAP 错误
当操作中出现 FaultContractAttribute 指定的错误条件时，将引发一个新的 System.ServiceModel.FaultException<TDetail>，其中指定的 SOAP 错误是类型参数。下面的示例演示如何在前面的过程和以下代码部分中显示的 SampleMethod 中引发 GreetingFault。
throw new FaultException<GreetingFault>(new GreetingFault("A Greeting error occurred. You said: " + msg));
 
    [ServiceContract(Namespace = "http://MyWCFService.GettingStartedLib")]
    public interface ISampleService
    {
        [OperationContract]
        [FaultContractAttribute(
            typeof(GreetingFault),
            Action = "http://www.contoso.com/GreetingFault",
            ProtectionLevel = ProtectionLevel.EncryptAndSign)]
        string SampleMethod(string msg);
    }

    [DataContractAttribute]
    public class GreetingFault
    {
        private string report;

        public GreetingFault(string message)
        {
            this.report = message;
        }

        [DataMemberAttribute]
        public string Message
        {
            get { return this.report; }
            set { this.report = value; }
        }
    }

    class SampleService : ISampleService
    {
        public string SampleMethod(string msg)
        {
            Console.WriteLine("Client said: " + msg);
            // Generate intermittent error behavior.
            Random rnd = new Random(DateTime.Now.Millisecond);
            int test = rnd.Next(5);
            if (test % 2 != 0)
                return "The service greets you: " + msg;
            else
                throw new FaultException<GreetingFault>(new GreetingFault("A Greeting error occurred. You said: " + msg));
        }
    }

 
Sending and Receiving Faults
SOAP 错误将错误条件信息从服务传送到客户端，并且在双工情况下，将这些信息以互操作方式从客户端传送到服务。通常情况下，服务会定义自定义错误内容并指定可以返回错误的操作。（有关更多信息，请参见定义和指定错误。）本主题讨论在出现相应的错误条件时服务或双工客户端如何发送这些错误，以及客户端或服务应用程序如何处理这些错误。有关 Windows Communication Foundation (WCF) 应用程序中的错误处理的概述，请参见在契约和服务中指定和处理错误。

发送 SOAP 错误
声明的 SOAP 错误是指其中的某个操作具有 System.ServiceModel.FaultContractAttribute 的错误，该属性指定自定义 SOAP 错误类型。未声明的 SOAP 错误是指那些未在相应操作的契约中指定的错误。
发送已声明的错误
若要发送已声明的 SOAP 错误，需要检测与 SOAP 错误相对应的错误条件，并引发一个新的 System.ServiceModel.FaultException<TDetail>，其中类型参数是在该操作的 FaultContractAttribute 中指定的类型的新对象。下面的代码示例演示如何使用 FaultContractAttribute 来指定SampleMethod 操作可以使用详细信息类型 GreetingFault 返回 SOAP 错误。
[OperationContract]
[FaultContractAttribute(
  typeof(GreetingFault),
  Action="http://www.contoso.com/GreetingFault",
  ProtectionLevel=ProtectionLevel.EncryptAndSign
  )]
string SampleMethod(string msg);

若要向客户端传送 GreetingFault 错误信息，需要捕捉相应的错误条件，并引发一个类型为 GreetingFault 的新System.ServiceModel.FaultException<TDetail>，其参数为一个新的 GreetingFault 对象，如下面的代码示例所示。如果客户端是 WCF 客户端应用程序，它会将其视为托管异常，其中，异常类型是 GreetingFault 类型的 System.ServiceModel.FaultException<TDetail>。
throw new FaultException<GreetingFault>(new GreetingFault("A Greeting error occurred. You said: " + msg));

 
发送未声明的错误
发送未声明的错误对于快速诊断和排除 WCF 应用程序中的问题而言非常有用，但是它作为调试工具的用处却很有限。一般来讲，在进行调试时，建议您使用 ServiceDebugBehavior.IncludeExceptionDetailInFaults 属性。在将此值设置为 true 时，客户端会将此类错误视为类型为ExceptionDetail 的 FaultException<TDetail> 异常。

 重要事项
因为托管异常可以公开内部应用程序信息，所以将 ServiceBehaviorAttribute.IncludeExceptionDetailInFaults 或ServiceDebugBehavior.IncludeExceptionDetailInFaults 设置为 true 可以允许 WCF 客户端获得有关内部服务操作异常的信息，包括个人身份信息或其他敏感信息。
因此，仅建议将 ServiceBehaviorAttribute.IncludeExceptionDetailInFaults 或 ServiceDebugBehavior.IncludeExceptionDetailInFaults 设置为 true 作为一种临时调试服务应用程序的方法。此外，以这种方式返回未处理的托管异常的方法的 WSDL 并不包含类型为 ExceptionDetail的 FaultException<TDetail> 的契约。客户端必须预见到发生未知 SOAP 错误（作为 System.ServiceModel.FaultException 对象返回到 WCF 客户端）的可能性，以便正确获取调试信息。


若要发送未声明的 SOAP 错误，会引发一个 System.ServiceModel.FaultException 对象（即，不是泛型类型 FaultException<TDetail>）并将该字符串传递给构造函数。它会作为一个已引发的 System.ServiceModel.FaultException 异常向 WCF 客户端应用程序公开，其中，可以通过调用FaultException<TDetail>.ToString 方法获得字符串。
 说明
如果声明了一个字符串类型的 SOAP 错误，然后将其作为一个 FaultException<TDetail> 在服务中引发（其中，类型参数是一个System.String），则会将字符串值赋给 FaultException<TDetail>.Detail 属性，并且无法从 FaultException<TDetail>.ToString 获得此值。


 
处理错误
在 WCF 客户端中，客户端应用程序感兴趣的、在通信过程中发生的 SOAP 错误将作为托管异常引发。尽管在任何程序的执行过程中都可能发生许多异常，但使用 WCF 客户端编程模型的应用程序可以期望处理由通信问题引发的以下两种类型的异常。
•	TimeoutException
•	CommunicationException
当某个操作超过指定的超时期限时，引发 TimeoutException 对象。
当服务或客户端上存在某些可恢复的通信错误条件时，引发 CommunicationException 对象。
CommunicationException 类具有两个重要的派生类型：FaultException 和泛型 FaultException<TDetail> 类型。
当侦听器接收到操作契约中未预料到或未指定的错误时，引发 FaultException 异常；这通常在对应用程序进行调试并且服务的 ServiceDebugBehavior.IncludeExceptionDetailInFaults 属性设置为 true 时发生。
如果在对双向操作（即，一个具有 OperationContractAttribute 属性并将其 IsOneWay 设置为 false 的方法）进行响应时接收到操作契约中指定的错误，则会在客户端上引发 FaultException<TDetail> 异常。

 说明
当 WCF 服务的 ServiceBehaviorAttribute.IncludeExceptionDetailInFaults 或 ServiceDebugBehavior.IncludeExceptionDetailInFaults 属性设置为 true 时，客户端会将此错误视为类型为 ExceptionDetail 的未声明 FaultException<TDetail>。客户端可以捕捉这一特定错误，也可以在 FaultException 的 catch 块中处理该错误。


通常，客户端和服务只对 FaultException<TDetail>、TimeoutException 和 CommunicationException 异常感兴趣。
 
 说明
当然，还会发生其他异常。意外的异常包括灾难性故障，如 System.OutOfMemoryException；通常情况下，应用程序不应该捕捉这些异常。


按照正确的顺序捕捉错误异常
因为 FaultException<TDetail> 派生自 FaultException，而 FaultException 派生自 CommunicationException，所以按照正确的顺序捕捉这些异常非常重要。例如，如果您首先在 try/catch 块中捕捉 CommunicationException，则会在此块中处理所有已指定的和未指定的 SOAP 错误；用于处理自定义 FaultException<TDetail> 异常的任何后续 catch 块永远得不到调用。
请牢记，一个操作可以返回任意数量的指定错误。每个错误都具有唯一的类型，必须单独进行处理。
在关闭通道时处理异常
以上大多数讨论都与在处理应用程序消息（即，在客户端应用程序调用 WCF 客户端对象上的操作时由客户端显式发送的消息）期间发送的错误有关。
即使对于本地对象，释放对象也会引发或者屏蔽在回收过程中发生的异常。使用 WCF 客户端对象时，也可能发生类似的情况。当您调用操作时，您是在通过已建立的连接发送消息。如果无法完全关闭连接或连接已经关闭，那么即使所有操作都正确返回，关闭通道也会引发异常。
通常，客户端对象通道以下列方式之一关闭：
•	在回收 WCF 客户端对象时。
•	在客户端应用程序调用 ClientBase<TChannel>.Close 时。
•	在客户端应用程序调用 ICommunicationObject.Close 时。
•	在客户端应用程序调用会话的终止操作时。
在所有情况下，关闭通道都会指示通道开始关闭所有可能正在发送消息以支持应用程序级复杂功能的基础通道。例如，当契约需要使用会话时，绑定便会尝试通过与服务通道交换消息来建立会话，直到会话建立。当通道关闭时，基础会话通道会通知服务会话已终止。在此情况下，如果通道已经中止、关闭或由于其他原因（例如，网络电缆被拔出）而变得不可用，则客户端通道无法通知服务通道会话已终止，从而引发异常。
在需要时中止通道
因为关闭通道还会引发异常，所以，建议您除了按照正确的顺序捕捉错误异常以外，还需要在 catch 块中中止在进行调用时使用的通道。
如果错误传送了特定于某个操作的错误信息，并且其他操作仍有可能使用该通道，则无需中止该通道（尽管这种情况非常少见）。在其他所有情况下，都建议您中止该通道。有关演示上述所有要点的示例，请参见预期异常。
下面的代码示例演示如何在基本客户端应用程序中处理 SOAP 错误异常，包括已声明的错误和未声明的错误。
 说明
这些示例代码没有使用 using 契约。因为关闭通道可能引发异常，所以建议您首先让应用程序创建一个 WCF 客户端，然后在同一个 try 块中打开、使用和关闭该 WCF 客户端。有关详细信息，请参见 WCF 客户端概述和避免出现与 Using 语句有关的问题。


 
public static void Main()
  {
    // Picks up configuration from the config file.
    SampleServiceClient wcfClient = new SampleServiceClient();
    try
    {
      // Making calls.
      Console.WriteLine("Enter the greeting to send: ");
      string greeting = Console.ReadLine();
      Console.WriteLine("The service responded: " + wcfClient.SampleMethod(greeting));

      Console.WriteLine("Press ENTER to exit:");
      Console.ReadLine();

      // Done with service. 
      wcfClient.Close();
      Console.WriteLine("Done!");
    }
    catch (TimeoutException timeProblem)
    {
      Console.WriteLine("The service operation timed out. " + timeProblem.Message);
      Console.ReadLine();
      wcfClient.Abort();
    }
    catch (FaultException<GreetingFault> greetingFault)
    {
      Console.WriteLine(greetingFault.Detail.Message);
      Console.ReadLine();
      wcfClient.Abort();
    }
    catch (FaultException unknownFault)
    {
      Console.WriteLine("An unknown exception was received. " + unknownFault.Message);
      Console.ReadLine();
      wcfClient.Abort();
    }
    catch (CommunicationException commProblem)
    {
      Console.WriteLine("There was a communication problem. " + commProblem.Message + commProblem.StackTrace);
      Console.ReadLine();
      wcfClient.Abort();
    }
  }

 
Using Sessions
在 Windows Communication Foundation (WCF) 应用程序中，“会话”将一组消息相互关联，从而形成对话。WCF 会话与 ASP.NET 应用程序中提供的会话对象不同，它们支持不同的行为，并且可通过不同的方式进行控制。本主题描述了会话在 WCF 应用程序中启用的功能以及如何使用这些功能。
Windows Communication Foundation 应用程序中的会话
当某个服务契约指定它需要会话时，该契约会指定所有调用（即，支持调用的基础消息交换）必须是同一对话的一部分。如果某个契约指定它允许使用会话但不要求使用会话，则客户端可以进行连接，并选择建立会话或不建立会话。如果会话结束，然后在同一个通道上发送消息，将会引发异常。
WCF 会话具有下列主要概念性功能：
•	它们由调用应用程序（WCF 客户端）显式启动和终止。
•	会话期间传递的消息按照接收消息的顺序进行处理。
•	会话将一组消息相互关联，从而形成对话。可以有不同类型的关联。例如，一个基于会话的通道可能会根据共享网络连接来关联消息，而另一个基于会话的通道可能会根据消息正文中的共享标记来关联消息。可以从会话派生的功能取决于关联的性质。
•	不存在与 WCF 会话相关联的常规数据存储区。
如果您熟悉 System.Web.SessionState.HttpSessionState 应用程序中的 ASP.NET 类以及该类提供的功能，则您可能会注意到，该类型的会话和 WCF 会话之间存在以下区别：
•	ASP.NET 会话总是由服务器启动。
•	ASP.NET 会话原本是无序的。
•	ASP.NET 会话提供了一种跨请求的常规数据存储机制。
本主题描述：
•	在服务模型层中使用基于会话的绑定时的默认执行行为。
•	基于 WCF 会话的、系统提供的绑定所提供的功能的类型。
•	如何创建声明会话要求的契约。
•	如何了解和控制会话的创建和终止以及会话与服务实例的关系。


使用会话的默认执行行为
尝试启动会话的绑定称为基于会话的绑定。通过将服务契约接口（或类）上的 ServiceContractAttribute.SessionMode 属性设置为System.ServiceModel.SessionMode 枚举值之一，服务契约指定它们要求、允许或拒绝基于会话的绑定。默认情况下，此属性的值为 Allowed，这意味着，如果客户端将基于会话的绑定用于 WCF 服务实现，则服务将建立并使用提供的会话。
当 WCF 服务接受客户端会话时，默认情况下启用以下功能：
1.	通过同一服务实例来处理 一个WCF 客户端对象之间的所有调用。
2.	不同的基于会话的绑定还会提供其他功能。
系统提供的会话类型
基于会话的绑定支持服务实例与特定会话的默认关联。但是，除了启用前面介绍的基于会话的实例化控制之外，不同的基于会话的绑定还支持不同的功能。
WCF 提供下列类型的基于会话的应用程序行为：
•	System.ServiceModel.Channels.SecurityBindingElement 支持基于安全的会话，其中，两个通信端采用统一的安全对话。有关详细信息，请参见 保证服务的安全. 例如，System.ServiceModel.WSHttpBinding 绑定（包含对安全会话和可靠会话的支持）默认情况下只使用对消息进行加密和数字签名的安全会话。
•	System.ServiceModel.NetTcpBinding 绑定支持基于 TCP/IP 的会话，以确保所有消息都由套接字级别的连接进行关联。
•	System.ServiceModel.Channels.ReliableSessionBindingElement 元素实现 WS-ReliableMessaging 规范，并提供对可靠会话的支持。在可靠会话中，可以配置消息以按顺序传递并且只传递一次，从而使消息在对话期间即使经过多个节点也可以确保收到。有关详细信息，请参见 可靠会话.
•	System.ServiceModel.NetMsmqBinding 绑定提供 MSMQ 数据报会话。有关详细信息，请参见 Windows Communication Foundation 中的队列.
设置 SessionMode 属性并不指定契约需要的会话类型，而只是指定契约需要一个会话。
 
创建一个需要会话的契约
创建需要会话的契约的原则是，必须在同一会话内执行服务契约声明的所有操作组，并且必须按顺序传递消息。若要断言服务契约需要的会话支持级别，请将服务契约接口或类上的 ServiceContractAttribute.SessionMode 属性设置为 System.ServiceModel.SessionMode 枚举的值以指定契约是否：
•	需要会话。
•	允许客户端建立会话。
•	禁止会话。
但是，设置 SessionMode 属性并不指定契约需要的基于会话的行为的类型。它指示 WCF 在运行时确认：在实现服务时，为服务配置的绑定（用于创建通信通道）是执行会话、不执行会话还是可以建立会话。同样，绑定可以使用它选择的任何类型的基于会话的行为（安全、传输、可靠或某种组合）来满足该要求。具体的行为取决于选择的 System.ServiceModel.SessionMode 值。如果为服务配置的绑定不符合 SessionMode 的值，则会引发异常。绑定及其创建的支持会话的通道可认为是基于会话的。
下面的服务契约指定 ICalculatorSession 中的所有操作必须在会话中进行交换。除了 Equals 方法之外，任何操作都不会向调用方返回值。但是，Equals 方法不使用参数，因此，在已将其中的数据传递到其他操作的会话内部只可以返回非零值。此契约需要会话正常工作。如果没有与特定客户端相关联的会话，则服务实例无法知道此客户端前面已经发送了哪些数据。

[ServiceContract(Namespace="http://Microsoft.ServiceModel.Samples"，SessionMode=SessionMode.Required)]
public interface ICalculatorSession
{
    [OperationContract(IsOneWay=true)]
    void Clear();
    [OperationContract(IsOneWay = true)]
    void AddTo(double n);
    [OperationContract(IsOneWay = true)]
    void SubtractFrom(double n);
    [OperationContract(IsOneWay = true)]
    void MultiplyBy(double n);
    [OperationContract(IsOneWay = true)]
    void DivideBy(double n);
    [OperationContract]
    double Equals();
}
如果服务允许会话，则当客户端启动一个会话时将建立并使用该会话；否则，不建立会话。
会话和服务实例
如果使用 WCF 中的默认实例化行为，则通过同一服务实例来处理 WCF 客户端对象之间的所有调用。因此，在应用程序级别上，可以将会话视为启用与本地调用行为相似的应用程序行为。例如，在创建本地对象时：
•	调用构造函数。
•	由同一个对象实例来处理对 WCF 客户端对象引用所做的所有后续调用。
•	在销毁对象引用时调用析构函数。
只要使用默认的服务实例行为，会话就会在客户端和服务之间启用一个相似的行为。如果服务协定需要或支持会话，则通过设置 IsInitiating 和 IsTerminating 属性，可以将一个或多个协定操作标记为启动或终止会话。
启动操作是必须作为新会话的第一个操作而调用的操作。只有在已调用至少一个启动操作之后才可以调用非启动操作。因此，可以通过声明一个启动操作来为服务创建某种会话构造函数，启动操作应设计为从与服务实例的开始相对应的客户端接收输入。（状态与会话相关联，但是，不与服务对象相关联。）
相反，终止操作是必须作为现有会话中的最后消息而调用的操作。默认情况下，在关闭与服务关联的会话之后，WCF 将回收服务对象及其上下文。因此，可以通过声明终止操作来创建某种析构函数，终止操作应设计为执行与服务实例的结束相对应的函数。
 说明
尽管默认的行为与本地构造函数和析构函数有相似之处，但仅仅是相似。任何 WCF 服务操作都可以是启动或终止操作，或同时为这两种操作。另外，在默认情况下，可以按任意顺序调用启动操作任意次数；一旦建立会话并与实例相关联后，便不会再创建其他会话，除非显式控制服务实例的生存期（通过操作 System.ServiceModel.InstanceContext 对象）。最后，状态与会话相关联，而不是与服务对象相关联。
 
例如，在上一实例中使用的 ICalculatorSession 协定需要 WCF 客户端对象在任何其他操作之前调用 Clear 操作，并且在它调用 WCF 操作时与此Equals 客户端对象的会话应该终止。下面的代码示例演示强制执行这些要求的协定。必须首先调用 Clear 来启动会话，并且会话在调用 Equals 时结束。 
[ServiceContract(Namespace="http://Microsoft.ServiceModel.Samples"，SessionMode=SessionMode.Required)]
public interface ICalculatorSession
{
    [OperationContract(IsOneWay=true，IsInitiating=true，IsTerminating=false)]
    void Clear();
    [OperationContract(IsOneWay = true，IsInitiating = false，IsTerminating = false)]
    void AddTo(double n);
    [OperationContract(IsOneWay = true，IsInitiating = false，IsTerminating = false)]
    void SubtractFrom(double n);
    [OperationContract(IsOneWay = true，IsInitiating = false，IsTerminating = false)]
    void MultiplyBy(double n);
    [OperationContract(IsOneWay = true，IsInitiating = false，IsTerminating = false)]
    void DivideBy(double n);
    [OperationContract(IsInitiating = false，IsTerminating = true)]
    double Equals();
}

服务不会启动与客户端的会话。在 WCF 客户端应用程序中，直接关系存在于基于会话的通道的生存期和会话本身的生存期之间。因此，客户端可通过创建新的基于会话的通道来创建新会话，并通过正常关闭基于会话的通道来关闭现有的会话。客户端通过调用以下项目之一来启动与服务终结点的会话：
•	通过调用 ChannelFactory<TChannel>.CreateChannel返回的通道上的ICommunicationObject.Open 。
•	由 ServiceModel 元数据实用工具 (Svcutil.exe) 生成的 WCF 客户端对象上的 ClientBase<TChannel>.Open。
•	任一类型的 WCF 客户端对象上的启动操作（默认情况下，所有操作都会启动）。当调用第一个操作时，WCF 客户端对象自动打开通道并启动会话。
通常，客户端通过调用以下项目之一来结束与服务终结点的会话：
•	通过调用 ChannelFactory<TChannel>.CreateChannel 返回的通道上的ICommunicationObject.Close。
•	由 Svcutil.exe 生成的 ClientBase<TChannel>.Close 客户端对象上的 WCF。
•	任一类型 WCF 客户端对象上的终止操作（默认情况下，不终止任何操作；协定必须显式指定终止操作）。当调用第一个终止操作时，WCF 客户端对象自动关闭通道并结束会话。
有关示例，请参阅如何：创建要求会话的服务以及默认服务行为和实例化示例。
有关以下内容的详细信息客户端和会话，请参阅使用客户端访问服务。
会话与 InstanceContext 设置的交互
协定中的 SessionMode 枚举与 ServiceBehaviorAttribute.InstanceContextMode 属性之间存在交互，该属性可控制通道和特定服务对象之间的关联。有关详细信息，请参见 会话、实例化和并发.
共享 InstanceContext 对象
通过自己执行关联，您还可以控制将哪个基于会话的通道或调用与哪个 InstanceContext 对象相关联。有关完整示例，请参见InstanceContextSharing。
会话和流
当您有大量的数据要传输时，WCF 中的流传输模式是整个在内存中缓冲和处理消息的默认行为的一个可行的替代方法。在流与基于会话的绑定一起调用时可能会产生意外行为。可通过单一通道（数据报通道）执行所有流调用，该通道不支持会话，即使将正在使用的绑定配置为使用会话也是如此。如果多个客户端通过基于会话的绑定对相同的服务对象进行流调用，并且将服务对象的并发模式设置为 single，同时将其实例上下文模式设置为 PerSession，则所用的调用必须经过数据报通道，因此一次只处理一个调用。一个或多个客户端因此可能会超时。通过将服务对象的InstanceContextMode 设置为 PerCall 或者将 Concurrency 设置为 multiple，可以解决此问题。
 说明
MaxConcurrentSessions 在此情况下不会产生任何影响，因为只有一个“会话”可用。

 
Synchronous and Asynchronous Operations
异步操作的类型
无论参数类型和返回值如何，WCF 中的所有服务协定都使用 WCF 特性来指定客户端和服务之间的特殊消息交换模式。WCF 自动将入站和出站消息路由到相应的服务操作或正在运行的客户端代码。
客户端仅只处理为特殊操作指定消息交换模式的服务协定。客户端可以为开发人员提供他们所选择的任何编程模型，但前提是找到了基础消息交换模式。因此，只要找到了指定的消息模式，服务也可以按任何方式来实现操作。
如果服务协定独立于服务或客户端实现，则可以在 WCF 应用程序中实现下列形式的异步执行：
•	客户端可以使用一个同步消息交换以异步方式调用请求/响应操作。
•	服务可以使用一个同步消息交换以异步方式实现请求/响应操作。
•	消息交换可以是单向的，而与客户端或服务的实现无关。
建议的异步方案
如果服务的调用会阻塞线程（如执行 I/O 工作），则在该服务操作实现中使用异步方法。在异步操作实现中，可尝试调用异步操作和方法来尽可能远地扩展异步调用。例如，从 BeginOperationOne()中调用BeginOperationTwo()。
在下列情况下，可在客户端应用程序或调用应用程序中使用异步方法：
•	如果从中间层应用程序调用操作。(有关以下内容的详细信息这种情况下，请参阅中间层客户端应用程序。)
•	如果在 ASP.NET 页中调用操作，可使用异步页。
•	如果从任何单线程的应用程序（如 Windows 窗体或 Windows Presentation Foundation (WPF)）调用操作。使用基于事件的异步调用模型时，将在 UI 线程上引发结果事件，从而向应用程序添加响应性而无需您自己处理多个线程。
•	通常，如果可在同步调用和异步调用之间进行选择，应选择异步调用。
实现异步服务操作
可以通过使用下列三种方法之一实现异步操作：
1.	基于任务的异步模式
2.	基于事件的异步模式
3.	IAsyncResult 异步模式
基于任务的异步模式
基于任务的异步模式是实现异步操作的首选方法，因为它最简单且最直接。若要使用此方法只需实现您的服务操作并且指定任务的返回类型<T>，其中 T 是逻辑运算返回的类型。例如:
public class SampleService:ISampleService   
{   
   // ...  
   public async Task<string> SampleMethodTaskAsync(string msg)   
   {   
      return Task<string>.Factory.StartNew(() =>   
      {   
         return msg;   
      });   
   }  
   // ...  
}  

警告
在使用基于任务的异步模式时，如果在等待操作完成时发生异常，可能会引发 T:System.AggregateException。该异常可在客户端或服务上发生。

 
基于事件的异步模式
支持基于事件的异步模式的服务将有一个或多个名为 MethodNameAsync 的操作。这些方法可能会创建同步版本的镜像，这些同步版本会在当前线程上执行相同的操作。该类还可能具有 MethodNameCompleted 事件，并且可能会具有 MethodNameAsyncCancel（或只是 CancelAsync）方法。希望调用操作的客户端将定义操作完成时要调用的事件处理程序，
下面的代码段演示如何使用基于事件的异步模式声明异步操作。
public class AsyncExample  
{  
    // Synchronous methods.  
    public int Method1(string param);  
    public void Method2(double param);  

    // Asynchronous methods.  
    public void Method1Async(string param);  
    public void Method1Async(string param，object userState);  
    public event Method1CompletedEventHandler Method1Completed;  

    public void Method2Async(double param);  
    public void Method2Async(double param，object userState);  
    public event Method2CompletedEventHandler Method2Completed;  

    public void CancelAsync(object userState);  

    public bool IsBusy { get; }  

    // Class implementation not shown.  
}  


 
IAsyncResult 异步模式
服务操作也可以按异步方式实现，具体方法是使用 .NET Framework 异步编程模式，并标记 <Begin> 方法的AsyncPattern属性为true 。在这种情况下，异步操作将以与同步操作相同的方式在元数据中公开，即作为单个操作随请求消息和相关的响应消息来公开。随后，客户端编程模型可以进行选择。客户端编程模型可以将这种模式表示为同步操作，也可以表示为异步操作，但前提是调用该服务时发生了请求-响应消息交换。
In general，with the asynchronous nature of the systems，you should not take a dependency on the threads. The most reliable way of passing data to various stages of operation dispatch processing is to use extensions.
有关示例，请参阅如何： 实现异步服务操作。
定义一个异步执行（而不考虑它在客户端应用程序中的调用方式）的协定操作 X：
•	使用 BeginOperation 和 EndOperation 模式定义两个方法。
•	BeginOperation 方法包括该操作的 in 和 ref 参数，并返回一个 IAsyncResult 类型。
•	EndOperation 方法包括一个 IAsyncResult 参数以及 out 和 ref 参数，并返回操作的返回类型。
有关示例，请参见下面的方法。
int DoWork(string data，ref string inout，out string outonly)  

若要创建异步操作，这两种方法应为：
[OperationContract(AsyncPattern=true)]
IAsyncResult BeginDoWork(string data，ref string inout，AsyncCallback callback，object state);

int EndDoWork(ref string inout，out string outonly，IAsyncResult result);

备注
OperationContractAttribute 属性仅应用于 BeginDoWork 方法。所得到的协定具有一个名为 DoWork 的 WSDL 操作。
 
客户端异步调用
WCF 客户端应用程序可使用之前介绍的三个异步调用模型中的任意一个
在使用基于任务的模型时，只需使用 await 关键字调用操作，如下面的代码段所示。
await simpleServiceClient.SampleMethodTaskAsync("hello，world");  

使用基于事件的异步模式只需添加事件处理程序，即可接收响应的通知 -- 将自动在用户界面线程上引发生成的事件。若要使用此方法，使用ServiceModel 元数据实用工具 (Svcutil.exe)同时指定两个/async和/tcv:Version35命令选项，如下所示以下示例。
svcutil http://localhost:8000/servicemodelsamples/service/mex /async /tcv:Version35  

这会生成一个服务协定，在该服务协定中，每个操作都作为 <Begin> 方法（其 AsyncPattern 属性设置为 true）和相应的 <End> 方法来建模。有关完整的示例使用ChannelFactory<TChannel>，请参阅如何： 调用操作以异步方式使用通道工厂。
在任何一种情况下，即使服务是以同步方式实现的，应用程序也可以异步方式调用操作，就如同应用程序可以使用同一个模式以异步方式调用本地同步方法一样。操作的实现方式对于客户端而言无关紧要；当响应消息到达时，其内容会调度到客户端的异步 <End>方法，并且客户端会检索相关信息。
单向消息交换模式
还可以创建一个异步消息交换模式，在该模式下，单向操作（其 OperationContractAttribute.IsOneWay 为 true 的操作，该操作没有相关的响应）可以由客户端或服务独立于另一端来单向发送。（这会将双工消息交换模式用于单向消息。）在这种情况下，服务协定指定单向消息交换，即，任一端均可根据相应的情况以（或者不以）异步调用/实现形式来实现。通常，当服务协定是单向消息交换时，这些实现极有可能是异步的，因为在发送消息之后，应用程序不会等待答复，而是继续执行其他工作。
基于事件的异步模式客户端和消息协定
基于事件的异步模型设计准则规定，如果返回了多个值，则一个值会作为 Result 属性返回，其他值会作为 EventArgs 对象上的属性返回。因此产生的结果之一是，如果客户端使用基于事件的异步命令选项导入元数据，且该操作返回多个值，则默认的 EventArgs 对象将返回一个值作为 Result 属性，返回的其余值是 EventArgs 对象的属性。
如果你想要接收此消息对象作为Result属性和使返回的值作为这个对象上的属性，使用/messageContract命令选项。这会生成一个签名，该签名会将响应消息作为EventArgs  对象上的Result 属性返回。然后，所有内部返回值就都是响应消息对象的属性。

如何：实现异步服务操作

在 Windows Communication Foundation (WCF) 应用程序中，服务操作可以按同步方式或异步方式实现，而无需指示客户端如何调用它。例如，异步服务操作可以同步调用，而同步服务操作可以异步调用。有关演示如何在客户端应用程序中以异步方式调用操作的示例，请参阅如何：以异步方式调用服务操作。有关以下内容的详细信息同步和异步操作，请参阅设计服务协定和同步和异步操作。本主题介绍异步服务操作的基本结构，代码并不完整。有关的服务和客户端的完整示例，请参阅异步。
按异步方式实现服务操作
1.	在服务协定中，按照 .NET 异步设计准则声明一个异步方法对。Begin 方法接收一个参数、一个回调对象和一个状态对象作为参数，并且返回一个 System.IAsyncResult 和一个匹配的 End 方法，该方法采用一个 System.IAsyncResult 作为参数并将返回值返回。有关异步调用的详细信息，请参阅异步编程设计模式。
2.	使用  System.ServiceModel.OperationContractAttribute 特性标记该异步方法对中的Begin方法，并将OperationContractAttribute.AsyncPattern 属性 (property) 设置为 true。例如，下面的代码执行步骤 1 和 2。
  [OperationContractAttribute(AsyncPattern=true)]
  IAsyncResult BeginServiceAsyncMethod(string msg，AsyncCallback callback，object asyncState);

  // Note: There is no OperationContractAttribute for the end method.
  string EndServiceAsyncMethod(IAsyncResult result);
}

3.	按照异步设计准则在服务类中实现 Begin/End 方法对。例如，下面的代码示例演示一个实现，在此实现中，异步服务操作的 Begin 和 End 部分都向控制台写入一个字符串，并且将 End 操作的返回值返回到客户端。有关完整的代码示例，请参见“示例”部分。
public IAsyncResult BeginServiceAsyncMethod(string msg，AsyncCallback callback，object asyncState) 
{
  Console.WriteLine("BeginServiceAsyncMethod called with: \"{0}\""，msg);
  return new CompletedAsyncResult<string>(msg);
}

public string EndServiceAsyncMethod(IAsyncResult r)
{
  CompletedAsyncResult<string> result = r as CompletedAsyncResult<string>;
  Console.WriteLine("EndServiceAsyncMethod called with: \"{0}\""，result.Data);
  return result.Data;
}
 
 
可靠服务
队列和可靠会话是 Windows Communication Foundation (WCF) 用于实现可靠消息传递的功能。本主题说明 WCF 的可靠消息传递功能。
可靠消息传递是指可靠消息源 (称为源) 将消息可靠地传送到可靠的消息目标 (称为目标)。
可靠消息传递执行以下功能：
•	保证消息从源发送到目标，而不管消息传送或传输是否失败。
•	使源和目标相互分离。即使源或目标不可用，此功能也能为源和目标提供独立的故障与恢复，以及消息的可靠传送和传输。
可靠消息传递经常伴随高延迟成本。延迟是消息从源到达目的地所需要的时间。因此，WCF 提供了以下类型的可靠消息传递：
•	可靠会话，它提供可靠的传输，而无需高延迟成本。
•	WCF 中的队列，它提供了可靠传送和源和目标之间的分离。
可靠会话
可靠会话使用 WS 可靠消息传递协议，提供源和目标之间的端到端可靠消息传送，而不管分隔消息（源和目标）终结点的中介的数量和类型如何。这包括不使用 SOAP 的任何传输中介（例如 HTTP 代理）或为了使消息在终结点之间流动所需的使用 SOAP 的中介（例如基于 SOAP 的路由器或网桥）。可靠会话使用内存中的传送窗口屏蔽 SOAP 消息级别的失败并在传输失败时重新建立连接。
可靠会话提供低延迟可靠消息传送。可靠会话通过任何代理或中介为 SOAP 消息提供的功能相当于 TCP 通过 IP 网桥为数据包提供的功能。有关以下内容的详细信息可靠会话，请参阅可靠会话。
队列
WCF 中的队列以高延迟为代价提供可靠的消息传送和源与目标之间的分离。WCF 排队的通信建立在消息队列 (MSMQ) 的基础之上。
MSMQ 作为可选组件随 Windows 提供。MSMQ 服务作为 Windows 服务运行。它捕获代表源的传输队列中要传输的消息，并将消息传递到目标队列。目标队列代表目标接受消息，待以后目标请求消息时传递。MSMQ 管理器实现可靠消息传递协议，使消息不会在传输中丢失。此协议可以是本机的，也可以是基于 SOAP 的协议（称为 SOAP 可靠消息传递协议 (SRMP)）。
在队列之间与可靠消息传送相耦合的分离，使松耦合的应用程序能够可靠地通信。与可靠会话不同，源和目标不必同时运行。这暗示可以出现这种情况：当源产生消息的速率和目标使用消息的速率不匹配时，队列实际上用作一种负载平衡机制。有关以下内容的详细信息队列，请参阅WCF 中的队列。
 
服务和事务
Windows Communication Foundation (WCF) 应用程序可以从客户端中启动事务，然后在服务操作中协调该事务。客户端可以启动事务和调用多个服务操作，并可确保服务操作作为一个单元提交或回滚。
通过为需要事务的服务操作指定 ServiceBehaviorAttribute 并设置其 TransactionIsolationLevel 和 TransactionScopeRequired 属性，可以启用服务协定中的事务行为。TransactionAutoComplete 参数指定在没有引发未处理异常的情况下，在其中执行方法的事务是否自动完成。有关以下内容的详细信息这些属性，请参阅ServiceModel 事务属性。
在服务操作中执行并由资源管理器管理的工作（如记录数据库更新）是客户端事务的一部分。
下面的示例演示如何使用 ServiceBehaviorAttribute 和 OperationBehaviorAttribute 属性来控制服务端的事务行为。
[ServiceBehavior(TransactionIsolationLevel = System.Transactions.IsolationLevel.Serializable)]  
public class CalculatorService: ICalculatorLog  
{  
    [OperationBehavior(TransactionScopeRequired = true，
                           TransactionAutoComplete = true)]  
    public double Add(double n1，double n2)  
    {  
        recordToLog(String.Format("Added {0} to {1}"，n1，n2));  
        return n1 + n2;  
    }  

    [OperationBehavior(TransactionScopeRequired = true， 
                               TransactionAutoComplete = true)]  
    public double Subtract(double n1，double n2)  
    {  
        recordToLog(String.Format("Subtracted {0} from {1}"，n1，n2));  
        return n1 - n2;  
    }  

}  
 
你可以通过使用 Ws-Atomictransaction 协议配置客户端和服务绑定，来启用事务和事务流，并设置 <transactionFlow >元素为true，如所示在下面的示例配置。
<client>  
    <endpoint address="net.tcp://localhost/ServiceModelSamples/service"   
          binding="netTcpBinding"   
          bindingConfiguration="netTcpBindingWSAT"   
          contract="Microsoft.ServiceModel.Samples.ICalculatorLog" />  
</client>  

<bindings>  
    <netTcpBinding>  
        <binding name="netTcpBindingWSAT"  
                transactionFlow="true"  
                transactionProtocol="WSAtomicTransactionOctober2004" />  
     </netTcpBinding>  
</bindings>  

客户端可以通过创建 TransactionScope，然后在该事务范围内调用服务操作来开始该事务。
using (TransactionScope ts = new TransactionScope(TransactionScopeOption.RequiresNew))  
{  
    //Do work here  
    ts.Complete();  
}  

 
实现服务协定
服务是一个类，会在一个或多个终结点公开客户端可用的功能。若要创建服务，请编写一个实现 Windows Communication Foundation (WCF)协定的类。可以通过两种方法执行此操作。可以将协定单独定义为接口，然后创建一个实现该接口的类。或者，可以通过将ServiceContractAttribute 属性放在该类本身，将 OperationContractAttribute 属性放在服务的客户端可用的方法上，来直接创建类和协定。

指定服务运行时行为
在已经设计（Designing Service Contracts）并实现服务协定（Implementing Service Contracts）之后，就可以配置服务运行时的操作行为。本主题讨论系统提供的服务和操作行为，并说明在何处查找更多信息来创建新行为。尽管有些行为是作为属性应用的，但很多行为是使用应用程序配置文件或以编程方式应用的。有关以下内容的详细信息 配置服务应用程序，请参阅 Configuring Services。
概述
协定定义相应类型的服务的输入、输出、数据类型和功能。实现一个服务协定将会创建一个类，当使用某个地址的绑定对该类进行配置时，该类会满足其实现的协定。客户端了解协定、绑定和地址信息等所有信息，如果没有它们，客户端将不能使用相应服务。
但是，操作详细信息（例如，线程处理问题或实例管理）对客户端是不透明的。在已实现服务协定之后，就可以使用行为配置大量操作特征。行为是一些对象，可通过设置运行时属性或通过在运行时中插入自定义类型来修改 Windows Communication Foundation (WCF) 运行时。有关以下内容的详细信息 通过创建用户定义的行为来修改运行时，请参阅 Extending ServiceHost and the Service Model Layer。
System.ServiceModel.ServiceBehaviorAttribute 和 System.ServiceModel.OperationBehaviorAttribute 属性是用途最广泛的行为，公开了最常请求的操作功能。因为它们是属性，所以应将其应用于服务或操作实现。其他行为（例如，System.ServiceModel.Description.ServiceMetadataBehavior 或 System.ServiceModel.Description.ServiceDebugBehavior）通常是使用应用程序配置文件进行应用的，但可以以编程方式使用它们。
本主题提供 ServiceBehaviorAttribute 和 OperationBehaviorAttribute 属性的概述，描述行为可以操作的不同范围，并为很多系统提供的不同范围的行为（ WCF 开发人员可能此感兴趣）提供快速说明。
 
ServiceBehaviorAttribute 和 OperationBehaviorAttribute
最重要的行为是 ServiceBehaviorAttribute 和 OperationBehaviorAttribute 属性，可以使用这两个属性来控制以下各项：
•	实例生存期
•	并发和同步支持
•	配置行为
•	事务行为
•	序列化行为
•	元数据转换
•	会话生存期
•	地址筛选和标头处理
•	模拟
•	若要使用这些属性，请使用适合对应范围的属性来标记服务或操作的实现并设置属性。
许多属性需要来自绑定的附加支持。例如，要求来自客户端的事务的操作必须配置为使用支持流事务的绑定。

Well-Known Singleton Services
可以使用 ServiceBehaviorAttribute 和 OperationBehaviorAttribute 属性来控制某些生存期，包括 InstanceContext 的生存期和实现操作的服务对象的生存期。
例如，ServiceBehaviorAttribute.InstanceContextMode 属性控制释放 InstanceContext 的频率，而OperationBehaviorAttribute.ReleaseInstanceMode 和 ServiceBehaviorAttribute.ReleaseServiceInstanceOnTransactionComplete 属性控制释放服务对象的时间。
但是，也可以自己创建服务对象以及创建使用该对象的服务主机。为此，您还必须将 ServiceBehaviorAttribute.InstanceContextMode 属性设置为 Single，否则在打开该服务主机时将引发异常。
可使用 ServiceHost.ServiceHost(Object，Uri[]) 构造函数创建此类服务。当您希望提供一个特定的对象实例供单一实例服务使用时，可以使用它作为实现自定义 System.ServiceModel.Dispatcher.IInstanceContextInitializer 的替代方法。当服务实现类型难以构造时（例如，它没有实现默认的无参数的公共构造函数），可以使用此重载。
请注意，在为此构造函数提供对象时，一些与 Windows Communication Foundation (WCF) 实例化行为相关的功能将有不同的工作方式。例如，在提供已知对象实例时，调用 InstanceContext.ReleaseServiceInstance 没有任何效果。同样，也将忽略所有其他实例释放机制。ServiceHost 类的行为总是像对于所有操作都将 OperationBehaviorAttribute.ReleaseInstanceMode 属性设置为 ReleaseInstanceMode.None 一样。
其他服务、终结点、协定和操作行为
服务行为（如 ServiceBehaviorAttribute 属性）在整个服务中运行。例如，如果将 ServiceBehaviorAttribute.ConcurrencyMode 属性设置为ConcurrencyMode.Multiple，则必须自己在服务中的每个操作内处理线程同步问题。终结点行为在终结点上运行，许多系统提供的终结点行为是针对客户端功能的。协定行为在协定级别上运行，操作行为修改操作的传递。
许多这些行为在特性上进行实现，并且可以像操作 ServiceBehaviorAttribute 和 OperationBehaviorAttribute 特性一样使用它们（通过将这些行为应用于相应的服务类或操作的实现）。其他行为（如 ServiceMetadataBehavior 或 ServiceDebugBehavior 对象）通常使用应用程序配置文件进行应用，但也可以以编程方式使用它们。
例如，可以通过使用 ServiceMetadataBehavior 对象来配置元数据的发布。

服务行为
下面的行为在服务上运行。
•	AspNetCompatibilityRequirementsAttribute。应用于 WCF 服务以指示该服务是否可以在 ASP.NET 兼容模式下运行。
•	ServiceAuthorizationBehavior。控制服务如何向客户端声明授权。
•	ServiceCredentials。配置服务凭据。使用此类可指定服务的凭据，如 X.509 证书。
•	ServiceDebugBehavior。启用 WCF 服务的调试和帮助信息功能。
•	ServiceMetadataBehavior。控制服务元数据和相关信息的发布。
•	ServiceSecurityAuditBehavior。指定安全性事件的审核行为。
•	ServiceThrottlingBehavior。配置运行时吞吐量设置，这些设置可以让您优化服务性能。

终结点行为
下面的行为在终结点上运行。许多这些行为在客户端应用程序中使用。
•	CallbackBehaviorAttribute。在双工客户端应用程序中配置回调服务实现。
•	CallbackDebugBehavior。启用 WCF 回调对象的服务调试。
•	ClientCredentials。允许用户配置客户端和服务凭据以及服务凭据身份验证设置以便在客户端上使用。
•	ClientViaBehavior。由客户端使用以指定应为其创建传输通道的统一资源标识符 (URI)。
•	MustUnderstandBehavior。指示 WCF 禁用 MustUnderstand 处理。
•	SynchronousReceiveBehavior。指示运行库对通道使用同步接收进程。
•	TransactedBatchingBehavior。优化支持事务性接收的传输的接收操作。

协定行为
•	DeliveryRequirementsAttribute。指定绑定必须提供给服务或客户端实现的功能要求。
操作行为
下面的操作行为指定操作的序列化和事务控制。
•	DataContractSerializerOperationBehavior。表示 System.Runtime.Serialization.DataContractSerializer 的运行时行为。
•	XmlSerializerOperationBehavior。控制 XmlSerializer 的运行时行为并将其与某个操作相关联。
•	TransactionFlowAttribute。指定服务操作接受事务标头所处的级别。

 
配置服务
在设计和实现服务协定后，即可配置服务。在其中可以定义和自定义如何向客户端公开服务，包括指定可以找到服务的地址、服务用于发送和接收消息的传输和消息编码，以及服务需要的安全类型。
此处使用的配置包括在代码中以强制方式或通过使用配置文件定义和自定义服务的各个方面的所有方法，例如指定其终结点地址、使用的传输及其安全方案。实际上，编写配置是 WCF 应用程序编程的主要部分。
本节内容
简化配置
从 .NET Framework 版本 4开始，WCF 附带一个新的默认配置模型，该模型简化了 WCF 配置要求。如果您没有为特定服务提供任何 WCF 配置，运行时将自动使用默认终结点、绑定和行为配置您的服务。
使用配置文件配置服务
可使用 Windows Communication Foundation (WCF) 配置技术对 .NET Framework 服务进行配置。通常情况下，向承载 WCF 服务的 Internet 信息服务 (IIS) 网站的 Web.config 文件添加 XML 元素。这些元素允许您更改详细信息，例如每台计算机上的终结点地址（用于与服务进行通信的实际地址）。
绑定
此外，WCF 包括几个绑定形式的系统提供的常见配置，这些绑定使您可以快速为客户端和服务的通信方式选择最基本的功能，例如所使用的传输、安全性和消息编码。
终结点
一个WCF服务的所有通讯都是通过服务的终结点发生。终结点包含协定、在绑定中指定的配置信息，以及指示查找服务或获取该服务相关信息的位置的地址。
保护服务
使用 WCF 和现有安全机制，可以将保密性、完整性、身份验证和授权实现到任何服务中。还可以审核安全成功和安全失败。
创建 WS-I 基本配置文件 1.1 交互服务
WS-I 基本配置文件 1.1 规范中概述了部署服务的需求，该服务可与其他任何平台或操作系统上的服务和客户端进行互操作。
 
简化配置
配置 Windows Communication Foundation (WCF) 服务是一项非常复杂的任务。该任务涉及多个不同选项，并且有时会很难确定需要哪些设置。虽然配置文件提高了 WCF 服务的灵活性，但是它们同时也带来了许多难以发现的问题。.NET Framework 4.6.1解决了这些问题，并向用户提供了一种减小服务配置大小和降低复杂性的方法。
简化配置
在 WCF 服务配置文件中，<system.serviceModel> 部分针对承载的每一服务各包含一个 <service> 元素。<service> 元素包含 <endpoint> 元素的集合（这些元素指定为各服务公开的终结点）以及一组服务行为（可选）。<endpoint> 元素指定终结点公开的地址、绑定和协定，以及绑定配置和终结点行为（可选）。<system.serviceModel> 部分还包含一个用于指定服务或终结点行为的 <behaviors> 元素。下面的示例演示配置文件的 <system.serviceModel> 部分。
<system.serviceModel>  
  <behaviors>  
    <serviceBehaviors>  
      <behavior name="MyServiceBehavior">  
        <serviceMetadata httpGetEnabled="true" />  
        <serviceDebug includeExceptionDetailInFaults="false"/>  
      </behavior>  
    </serviceBehaviors>  
  </behaviors>  
  <bindings>  
   <basicHttpBinding>  
      <binding name="MyBindingConfig"  
               maxBufferSize="100"  
               maxReceiveBufferSize="100" />  
   </basicHttpBinding>  
   </bindings>   <services>  
    <service behaviorConfiguration="MyServiceBehavior"  
             name="MyService">  
      <endpoint address=""  
                binding="basicHttpBinding"  
                contract="ICalculator"  
                bindingConfiguration="MyBindingConfig" />  
      <endpoint address="mex"  
                binding="mexHttpBinding"  
                contract="IMetadataExchange"/>  
    </service>  
  </services>  
</system.serviceModel>  
 
.NET Framework 4.6.1 删除了对<service> 元素的要求，使得配置WCF服务更加容易。如果未添加 <service> 部分或在 <service> 部分中添加任何终结点，并且服务未以编程方式定义任何终结点，则会向服务自动添加一组默认终结点，每个服务基址和服务实现的每个协定各对应一个终结点。在上述每个终结点中，终结点地址与基址相对应，绑定由基址方案确定，协定即为服务实现的协定。如果您不需要指定任何终结点或服务行为，或者不需要更改任何绑定设置，则完全不必指定服务配置文件。如果服务实现了两个协定，并且主机同时启用了 HTTP 和 TCP 传输，服务主机将创建四个默认终结点，使用每个传输的每一协定各对应一个终结点。若要创建默认终结点，服务主机必须了解要使用的绑定。这些设置是在<system.serviceModel>部分的<protocolMappings>部分中指定的。<protocolMappings> 部分包含映射到绑定类型的传输协议方案的列表。服务主机使用传递到它的基址来确定要使用的绑定。下面的示例使用 <protocolMappings> 元素。
警告
更改默认配置元素（如绑定或行为）可能会影响在配置层次结构的较低级别中定义的服务，因为这些服务可能使用这些默认绑定和行为。因而，更改默认绑定和行为的任何人员都需要注意，这些更改可能会影响层次结构中的其他服务。

备注
承载于 Internet 信息服务 (IIS) 或 Windows 进程激活服务 (WAS) 下的服务使用虚拟目录作为其基址。

<protocolMapping>  
  <add scheme="http"     binding="basicHttpBinding" bindingConfiguration="MyBindingConfiguration"/>  
  <add scheme="net.tcp"  binding="netTcpBinding"/>  
  <add scheme="net.pipe" binding="netNamedPipeBinding"/>  
  <add scheme="net.msmq" binding="netMSMQBinding"/>  
</protocolMapping>  

在上一示例中，基址以“http”方案开头的终结点使用 BasicHttpBinding。基址以“net.tcp”方案开头的终结点使用 NetTcpBinding。您可以在本地 App.config 或 Web.config 文件中重写相应设置。
<protocolMappings> 部分中的每个元素必须指定方案和绑定。该元素可以选择指定 bindingConfiguration 特性，该特性在配置文件的 <bindings> 部分中指定绑定配置。如果未指定 bindingConfiguration，则使用相应绑定类型的匿名绑定配置。
使用 <behavior> 部分中的匿名 <serviceBehaviors> 部分为默认终结点配置服务行为。<behavior> 中的任何未命名 <serviceBehaviors> 元素用于配置服务行为。例如，下面的配置文件对主机中的所有服务启用服务元数据发布。
<system.serviceModel>  
    <behaviors>  
      <serviceBehaviors>  
        <behavior>  
          <serviceMetadata httpGetEnabled="True"/>  
        </behavior>  
      </serviceBehaviors>  
    </behaviors>    <!-- No <service> tag is necessary. Default endpoints are added to the service -->  
    <!-- The service behavior with name="" is picked up by the service -->  
 </system.serviceModel>  
使用 <behavior> 部分中的匿名 <serviceBehaviors> 部分配置终结点行为。
下面示例中的配置文件使用简化配置模型，它等效于本主题开头的配置文件。
<system.serviceModel>  
    <behaviors>  
      <serviceBehaviors>  
        <behavior>  
          <serviceMetadata httpGetEnabled="True"/>  
          <serviceDebug includeExceptionDetailInFaults="false"/>  
        </behavior>  
      </serviceBehaviors>  
</behaviors>    
<bindings>  
       <basicHttpBinding>  
          <binding maxBufferSize="100"  
                   maxReceiveBufferSize="100" />  
       </basicHttpBinding>  
    </bindings>    <!-- No <service> tag is necessary. Default endpoints will be added to the service -->  
    <!-- The service behavior with name="" will be picked up by the service -->  
    <protocolMapping>  
      <add scheme="http"     binding="basicHttpBinding" / </protocolMapping>  
  </system.serviceModel>  
重要
此功能只与 WCF 服务配置相关，与客户端配置无关。大多数时候，使用 svcutil.exe 之类的工具或从 Visual Studio 添加服务引用将生成 WCF 客户端配置。如果你要手动配置 WCF 客户端将需要添加<客户端 > 的配置元素，并指定您希望调用任何终结点。
 
使用配置文件配置服务
通过使用配置文件配置 Windows Communication Foundation (WCF) 服务，可提供在部署时而非设计时提供终结点和服务行为数据的灵活性。本主题概述了当前可用的主要技术。
可使用 WCF 配置技术对 .NET Framework 服务进行配置。通常情况下，向承载 WCF 服务的 Internet 信息服务 (IIS) 网站的 Web.config 文件添加 XML 元素。通过这些元素，可以逐台计算机更改详细信息，例如终结点地址（用于与服务进行通信的实际地址）。此外，WCF 包括几个系统提供的元素，可用于快速选择服务的最基本的功能。从 .NET Framework 版本 4开始，WCF 附带一个新的默认配置模型，该模型简化了WCF 配置要求。如果您没有为特定服务提供任何 WCF 配置，运行时将自动使用一些标准终结点和默认绑定/行为配置您的服务。实际上，编写配置是 WCF 应用程序编程的主要部分。
有关详细信息，请参见为服务配置绑定。有关以下项的列表 最常使用的元素的列表，请参阅 System-Provided Bindings. 有关以下内容的详细信息 默认终结点、绑定和行为，请参阅 Simplified Configuration 和 Simplified Configuration for WCF Services.
重要
在部署并行方案（其中部署了服务的两个不同版本）时，必须指定配置文件中引用的程序集的部分名称。这是因为配置文件将在服务的所有版本间共享，并可在不同版本的 .NET Framework 下运行。
System.Configuration：Web.config 和 App.config
WCF 使用 .NET Framework的 System.Configuration 配置系统。
在 Visual Studio中配置服务时，使用 Web.config 文件或 App.config 文件指定设置。配置文件名称的选择由为服务选择的宿主环境确定。如果正在使用 IIS 来承载服务，则使用 Web.config 文件。如果正在使用任何其他宿主环境，则使用 App.config 文件。
在 Visual Studio中，名为 App.config 的文件可用于创建最终的配置文件。实际用于配置的最终名称取决于程序集名称。例如，名为“Cohowinery.exe”的程序集具有的最终配置文件名称为“Cohowinery.exe.config”。但是，只需要修改 App.config 文件。在编译时，对该文件所做的更改会自动应用于最终应用程序配置文件。
在使用 App.config 文件的过程中，当应用程序启动并应用配置时，文件配置系统会将 App.config 文件与 Machine.config 文件的内容合并。此机制允许在 Machine.config 文件中定义计算机范围的设置。可以使用 App.config 文件重写 Machine.config 文件的设置；也可以锁定 Machine.config 文件中的设置以应用它们。对于 Web.config，配置系统会将应用程序目录之下的所有目录中的 Web.config 文件合并到要应用的配置中。有关以下内容的详细信息 配置和设置属性的更多信息，请参见 System.Configuration 命名空间中的主题。
 
配置文件的主要部分
配置文件中的主要部分包括以下元素。
<system.ServiceModel>  

   <services>  
   <!—- Define the service endpoints. This section is optional in the new  
    default configuration model in .NET Framework 4. -->  
      <service>  
         <endpoint/>  
      </service>  
   </services>  

   <bindings>  
   <!-- Specify one or more of the system-provided binding elements，
    for example，<basicHttpBinding> -->   
   <!-- Alternatively，<customBinding> elements. -->  
      <binding>  
      <!-- For example，a <BasicHttpBinding> element. -->  
      </binding>  
   </bindings>  

   <behaviors>  
   <!-- One or more of the system-provided or custom behavior elements. -->  
      <behavior>  
      <!-- For example，a <throttling> element. -->  
      </behavior>  
   </behaviors>  

</system.ServiceModel>  
备注
绑定部分和行为部分是可选的，只在需要时才包括。
<服务 > 元素
•	services 元素包含应用程序承载的所有服务的规范。从 .NET Framework 4中的简化配置模型开始，此部分是可选的。
<services>
< endpoints> 元素
每个服务都具有以下属性：
•	name。指定提供服务协定的实现的类型。这是完全限定名称，其中包含命名空间、句点和类型名称。例如，"MyNameSpace.myServiceType"。
•	behaviorConfiguration。指定一个在 behaviors 元素中找到的 behavior 元素的名称。指定的行为控制操作，例如服务是否允许模拟。如果它的值是空的，或者未提供任何 behaviorConfiguration ，则向服务中添加默认服务行为集。
•	<service>
<endpoint > 元素
每个终结点都需要以下属性表示的地址、绑定和协定：
•	address。指定服务的统一资源标识符 (URI)，它可以是一个绝对地址，或是一个相对于服务基址给定的地址。如果设置为空字符串，则指示在创建服务的 ServiceHost 时，终结点在指定的基址上可用。
•	binding。通常，指定一个类似 WSHttpBinding的系统提供的绑定，但也可以指定一个用户定义的绑定。指定的绑定确定传输协议类型、安全和使用的编码，以及是否支持或启用可靠会话、事务或流。
•	bindingConfiguration。如果必须修改绑定的默认值，则可通过在 bindings 元素中配置相应的 binding 元素来执行此操作。此属性应赋予与用于更改默认值的 name 元素的 binding 属性相同的值。如果未提供任何名称，或者在绑定中未指定任何 bindingConfiguration ，则在终结点中使用绑定类型的默认绑定。
•	contract。指定定义协定的接口。这是在由 name 元素的 service 属性指定的公共语言运行库 (CLR) 类型中实现的接口。
•	<终结点 > 元素引用
 
< bindings> 元素
bindings 元素包含可由任何服务中定义的任何终结点使用的所有绑定的规范。
<bindings>
<binding> 元素
在 bindings 元素中包含的 binding 元素可以是系统提供的绑定之一（请参阅 System-Provided Bindings），也可以是自定义绑定（请参阅 Custom Bindings）。binding 元素具有 name 属性，此属性将绑定与 endpoint 元素的 bindingConfiguration 特性中指定的终结点相关联。如果未指定任何名称，则该绑定对应于该绑定类型的默认值。
有关以下内容的详细信息配置服务和客户端，请参阅配置 Windows Communication Foundation 应用程序。
<binding>
<behaviors> 元素
这是定义服务行为的 behavior 元素的容器元素。
<behaviors>
< behavior> 元素
每个 behavior 元素均由 name 属性进行标识，并提供系统提供的行为（例如 <throttling>）或自定义行为。如果未提供任何名称，则该行为元素对应于默认服务或终结点行为。
<behavior>
 
如何使用绑定和行为配置
在WCF 中，通过在配置中使用引用系统，可以很方便地在终结点之间共享配置。与绑定相关的配置值在 <binding>部分的bindingConfiguration 元素中进行分组，而不是直接将配置值分配到终结点。绑定配置是一组命名的绑定设置。然后，终结点可以通过名称来引用 bindingConfiguration 。
<?xml version="1.0" encoding="utf-8"?>  
<configuration>  
 <system.serviceModel>  
  <bindings>  
    <basicHttpBinding>  
     <binding name="myBindingConfiguration1" closeTimeout="00:01:00" />  
     <binding name="myBindingConfiguration2" closeTimeout="00:02:00" />  
     <binding closeTimeout="00:03:00" />  <!—- Default binding for basicHttpBinding -->  
    </basicHttpBinding>  
     </bindings>  
     <services>  
      <service name="MyNamespace.myServiceType">  
       <endpoint   
          address="myAddress" binding="basicHttpBinding"   
          bindingConfiguration="myBindingConfiguration1"  
          contract="MyContract"  />  
       <endpoint   
          address="myAddress2" binding="basicHttpBinding"   
          bindingConfiguration="myBindingConfiguration2"  
          contract="MyContract" />  
       <endpoint   
          address="myAddress3" binding="basicHttpBinding"   
          contract="MyContract" />  
       </service>  
      </services>  
    </system.serviceModel>  
</configuration>  
在 <binding>元素中设置 bindingConfiguration 的 name  。name必须是绑定类型的范围内的唯一字符串 — 在这种情况下<basicHttpBinding>，或者是引用默认绑定的空值。通过将 bindingConfiguration 属性设置为此字符串，终结点链接到该配置。
 
以相同方式实现 behaviorConfiguration ，如以下示例中所示。
<?xml version="1.0" encoding="utf-8"?>  
<configuration>  
  <system.serviceModel>  
    <behaviors>  
      <endpointBehaviors>  
        <behavior name="myBehavior">  
           <callbackDebug includeExceptionDetailInFaults="true" />  
         </behavior>  
      </endpointBehaviors>  
      <serviceBehaviors>  
        <behavior>  
          <serviceMetadata httpGetEnabled="true" />  
        </behavior>  
      </serviceBehaviors>  

    </behaviors>  
    <services>  
     <service name="NewServiceType">  
       <endpoint   
          address="myAddress3" behaviorConfiguration="myBehavior"  
          binding="basicHttpBinding"  
          contract="MyContract" />  
      </service>  
    </services>  
   </system.serviceModel>  
</configuration>  
请注意，向服务中添加了默认服务行为集。此系统允许终结点共享公共配置而不用重新定义设置。如果需要计算机范围，则在 Machine.config 中创建绑定或行为配置。配置设置在所有 App.config 文件中可用。通过 Configuration Editor Tool (SvcConfigEditor.exe) 可以很方便地创建配置。
 
行为合并
当您需要统一使用一组公共行为时，利用行为合并功能，可更加轻松地管理行为。此功能允许您在配置层次结构的各个层上指定行为，并使服务能够从配置层次结构的多个层继承行为。为了演示此功能的工作方式，假定您的 IIS 中包含以下虚拟目录布局：
~\Web.config~\Service.svc~\Child\Web.config~\Child\Service.svc
~\Web.config 文件包含以下内容：
<configuration>  
  <system.serviceModel>  
    <behaviors>  
      <serviceBehaviors>  
        <behavior>  
          <serviceDebug includeExceptionDetailInFaults="True" />  
        </behavior>  
      </serviceBehaviors>  
    </behaviors>  
  </system.serviceModel>  
</configuration>  

具有一个位于 ~\Child\Web.config 并包含以下内容的子 Web.config：
<configuration>  
  <system.serviceModel>  
    <behaviors>  
      <serviceBehaviors>  
        <behavior>  
          <serviceMetadata httpGetEnabled="True" />  
        </behavior>  
      </serviceBehaviors>  
    </behaviors>  
  </system.serviceModel>  
</configuration>  
位于 ~\Child\Service.svc 的服务的行为如同该服务具有 serviceDebug 和 serviceMetadata 行为一样。位于 ~\Service.svc 的服务只具有 serviceDebug 行为。发生的情况是，名称相同的两个行为集合（此情况下为空字符串）将合并。
你可以通过使用来清除行为集合<清除> 标记，并使用从集合中移除各个行为<删除> 标记。例如，子服务中的以下两个配置结果只具有serviceMetadata 行为：
<configuration>  
  <system.serviceModel>  
    <behaviors>  
      <serviceBehaviors>  
        <behavior>  
          <remove name="serviceDebug"/>  
          <serviceMetadata httpGetEnabled="True" />  
        </behavior>  
      </serviceBehaviors>  
    </behaviors>  
  </system.serviceModel>  
</configuration>  

<configuration>  
  <system.serviceModel>  
    <behaviors>  
      <serviceBehaviors>  
        <behavior>  
          <clear/>  
          <serviceMetadata httpGetEnabled="True" />  
        </behavior>  
      </serviceBehaviors>  
    </behaviors>  
  </system.serviceModel>  
</configuration>  
对无名称行为集合执行行为合并（如上所示），并对命名行为集合执行行为合并。
行为合并在 IIS 宿主环境中进行，在该环境中，Web.config 文件将以分层方式与根 Web.config 文件和 machine.config 合并。但行为合并也可在应用程序环境中进行，在该环境中，machine.config 可与 App.config 文件合并。
行为合并适用于配置中的终结点行为和服务行为。如果子行为集合包含一个已显示在父行为集合中的行为，则子行为将重写父行为。因此，如果父行为集合具有<serviceMetadata httpGetEnabled="False" />而子行为集合具有<serviceMetadata httpGetEnabled="True" />，则子行为将重写行为集合中的父行为并且 httpGetEnabled 将为"true"。
在代码中配置 WCF 服务
通过 Windows Communication Foundation (WCF)，开发人员可以使用配置文件或代码来配置服务。当部署之后需要对服务进行配置时，配置文件十分有用。在使用配置文件时，IT专业人员只需要更新配置文件，无需重新编译。不过，配置文件可能十分复杂，难以维护。不支持对配置文件进行调试，并且将按名称来引用配置元素，这使得配置文件的创作易于出错且较为困难。通过WCF，您还可以使用代码来配置服务。在早期版本的 WCF（4.0 及更早版本）中，用代码来配置服务在自承载方案中十分方便，可以在调用 ServiceHost.Open 之前，使用ServiceHost 类配置终结点和行为。但是，在 Web 承载方案中，您不具备针对 ServiceHost 类的直接访问权限。若要配置 Web 承载的服务，您需要创建 System.ServiceModel.ServiceHostFactory，后者会创建 ServiceHostFactory 并执行任何所需的配置。从 .NET 4.5 起，WCF 提供了一种使用代码来配置自承载服务和 Web 承载服务的更方便的方法。
Configure 方法
只需在您的服务实现类中使用以下签名定义名为 Configure 的公共静态方法：
public static void Configure(ServiceConfiguration config)  
Configure 方法采用 ServiceConfiguration 实例，使开发者可以添加终结点和行为。在打开服务主机之前，由 WCF 调用此方法。定义后，将忽略 app.config 或 web.config 文件中指定的任何服务配置设置。
下面的代码段阐释如何定义 Configure 方法和添加服务终结点、终结点行为以及服务行为：
public class Service1 : IService1  
    {  
        public static void Configure(ServiceConfiguration config)  
        {  
            ServiceEndpoint se = new ServiceEndpoint(new ContractDescription("IService1")，new BasicHttpBinding()，new EndpointAddress("basic"));  
            se.Behaviors.Add(new MyEndpointBehavior());  
            config.AddServiceEndpoint(se);  

            config.Description.Behaviors.Add(new ServiceMetadataBehavior { HttpGetEnabled = true });  
            config.Description.Behaviors.Add(new ServiceDebugBehavior { IncludeExceptionDetailInFaults = true });  
        }  

        public string GetData(int value)  
        {  
            return string.Format("You entered: {0}"，value);  
        }  

        public CompositeType GetDataUsingDataContract(CompositeType composite)  
        {  
            if (composite == null)  
            {  
                throw new ArgumentNullException("composite");  
            }  
            if (composite.BoolValue)  
            {  
                composite.StringValue += "Suffix";  
            }  
            return composite;  
        }  
    }  
要为服务启用协议（如 https），可以显式添加使用协议的终结点，也可以通过调用 ServiceConfiguration.EnableProtocol(Binding) 自动添加终结点，这样可为与协议兼容的每个基址和定义的每个服务协定添加终结点。下面的代码演示如何使用 ServiceConfiguration.EnableProtocol 方法：
public class Service1 : IService1   
{   
    public string GetData(int value);   
    public static void Configure(ServiceConfiguration config)   
    {   
        // Enable "Add Service Reference" support   
       config.Description.Behaviors.Add( new ServiceMetadataBehavior { HttpGetEnabled = true });   
       // set up support for http，https，net.tcp，net.pipe   
       config.EnableProtocol(new BasicHttpBinding());   
       config.EnableProtocol(new BasicHttpBinding());   
       config.EnableProtocol(new NetTcpBinding());   
       config.EnableProtocol(new NetNamedPipeBinding());   
       // add an extra BasicHttpBinding endpoint at http:///basic   
       config.AddServiceEndpoint(typeof(IService1)，new BasicHttpBinding(),"basic");   
    }   
}   
<protocolMappings>部分中的设置仅在没有以编程方式添加应用程序终结点到ServiceConfiguration的时候才会被使用。你可以调用LoadFromConfiguration来可选地从默认应用程序配置文件中载入服务配置，然后更改设置。LoadFromConfiguration() 类还允许您从集中式配置加载配置。下面的代码演示如何实现这一点：
public class Service1 : IService1   
{   
    public void DoWork();   
    public static void Configure(ServiceConfiguration config)   
    {   
          config.LoadFromConfiguration(ConfigurationManager.OpenMappedExeConfiguration(new ExeConfigurationFileMap { ExeConfigFilename = @"c:\sharedConfig\MyConfig.config" }，ConfigurationUserLevel.None));   
    }   
}  
重要
请注意，LoadFromConfiguration忽略 <host> 中的设置 <service> 标记 <system.serviceModel>。从概念上讲，<host> 即将主机配置不服务配置，它获取加载之前执行此配置方法。
  
Windows Communication Foundation 绑定
绑定指定 Windows Communication Foundation (WCF) 服务终结点与其他终结点进行通信的方式。绑定最起码必须指定要使用的传输（如 HTTP 或 TCP）。你还可以通过绑定来设置其他特征，如安全和事务支持。

Windows Communication Foundation 绑定概述
绑定是用于指定连接到 Windows Communication Foundation (WCF) 服务终结点所必需的通信详细信息的对象。WCF 服务中的每个终结点都要求正确指定绑定。本主题概述了绑定所定义的通信详细信息类型、绑定的元素、WCF 中包含哪些绑定以及如何为终结点指定绑定。
绑定所定义的内容
绑定中的信息可能非常基本，也可能非常复杂。最基本的绑定仅指定连接终结点所必需的传输协议（如 HTTP）。一般来说，绑定包含的有关如何连接到终结点的信息属于以下类别中的一种。
协议
确定要使用的安全机制：可靠消息传递功能或事务上下文流设置。
编码
确定消息编码（例如，文本或二进制）。
传输
确定要使用的基础传输协议（例如，TCP 或 HTTP）。
绑定的元素
绑定基本上由绑定元素的有序堆栈组成，其中每个元素都指定了连接到服务终结点所必需的通信信息的一部分。该堆栈中最底下的两层都是必需的。该堆栈的最底层为传输绑定元素，而紧挨着它的上面一层为包含消息编码规范的元素。用于指定其他通信协议的可选绑定元素位于这两个必需元素的上面。有关以下内容的详细信息这些绑定元素以及它们正确的顺序，请参阅自定义绑定。
系统提供的绑定
绑定中的信息可能十分复杂，而且某些设置可能与其他设置不兼容。因此，WCF 包含一组系统提供的绑定。这些绑定旨在满足大多数应用程序要求。下面的类表示系统提供的绑定的一些示例：
BasicHttpBinding：一个 HTTP 协议绑定，适用于连接到符合 WS-I 基本配置文件规范的 Web 服务（例如，基于 ASP.NET Web 服务的服务）。
WSHttpBinding：一个可互操作的绑定，适用于连接到符合 WS-* 协议的终结点。
NetNamedPipeBinding：使用 .NET Framework 连接到同一计算机上的其他 WCF 终结点。
NetMsmqBinding：使用 .NET Framework 创建与其他 WCF 终结点的排队消息连接。
有关完整列表，包含的所有描述WCF-提供的绑定，请参阅系统提供的绑定。
使用自己的绑定
如果系统提供的绑定都不具有服务应用程序所需的正确功能组合，则可以创建自己的绑定。有两种方法可以实现此目的。您可以使用 CustomBinding 对象从预先存在的绑定元素创建新的绑定，也可以通过从 Binding 绑定派生来创建完全由用户定义的绑定。有关以下内容的详细信息创建你自己绑定使用这两种方法，请参阅自定义绑定和创建用户定义绑定。
使用绑定
使用绑定需要执行两个基本步骤：
选择或定义绑定。最简单的方法就是选择 WCF 包含的系统提供绑定中的一个，并且通过该绑定的默认设置来使用它。您还可以选择一个系统提供的绑定，然后根据您的要求重新设置它的属性值。或者，您可以创建一个自定义绑定或用户定义的绑定，以实现更高程度的控制和自定义。
创建一个使用所选择或定义的绑定的终结点。
代码和配置
可以通过两种方式来定义绑定：通过代码或通过配置。这两种方法与您使用的是系统提供的绑定还是自定义绑定无关。通常，使用代码可以使您在设计时对绑定的定义拥有完全的控制。另一方面，使用配置则使系统管理员或 WCF 服务或客户端的用户可以更改绑定的参数，而不必重新编译服务应用程序。由于无法预测用于部署 WCF 应用程序的特定计算机要求，因而通常需要这种灵活性。通过将绑定（和寻址）信息保持在代码外部，人们可以更改这些信息，而不必重新编译或重新部署应用程序。请注意，代码中定义的绑定是在配置中指定的绑定之后创建的，这使得代码定义的绑定可以覆盖配置中定义的任何绑定。
 
系统提供的绑定
绑定可指定在与终结点通话时所使用的通信机制，并指示如何连接到终结点。绑定包含以下元素：
•	协议堆栈确定用于发送到终结点的消息的安全性、可靠性和上下文流设置。
•	传输确定将消息发送到终结点时使用的基础传输协议，例如 TCP 或 HTTP。
•	编码确定用于发送到终结点的消息的网络编码，例如，文本/XML、二进制或消息传输优化机制 (MTOM)。
本主题介绍系统提供的所有 Windows Communication Foundation (WCF) 绑定。如果这些都不符合应用程序的确切标准，则你可以创建自定义绑定。有关以下内容的详细信息创建自定义绑定，请参阅自定义绑定。
通过支持 WS-Federation 协议的安全的、可互操作的绑定，联盟中的组织可以高效地对用户进行身份验证和授权。
重要
始终选择包括安全性的绑定。默认情况下，除之外的所有绑定 <basicHttpBinding >元素启用了安全性。如果不选择安全绑定或禁用安全性，请务必以某种其他方式保护数据，如将其存储在受保护的数据中心中或隔离网络上。
重要
除非以某种其他方式保护数据，否则决不要将双工协定与不支持安全性或已禁用安全性的绑定一起使用。
系统提供的绑定
 
使用绑定配置服务和客户端
绑定是指定连接到终结点所需的通信详细信息的对象。更具体地说，绑定包含用于创建客户端或服务运行时的配置信息，创建方法是定义用于各个终结点或客户端通道的传输、连网格式（消息编码）和协议的具体内容。若要创建运行的 Windows Communication Foundation (WCF)服务，服务中的每个终结点都需要一个绑定。本主题解释什么是绑定、如何定义绑定以及如何为终结点指定特定的绑定。
绑定所定义的内容
绑定中的信息可能非常基本，也可能非常复杂。最基本的绑定仅指定连接终结点所必需的传输协议（如 HTTP）。一般来说，绑定包含的有关如何连接到终结点的信息属于下表中的某一类别。
协议
确定要使用的安全机制（可靠消息传递功能或事务上下文流设置）。
传输
确定要使用的基础传输协议（例如，TCP 或 HTTP）。
编码
确定消息编码（例如，文本/XML、二进制或消息传输优化机制），该编码确定消息如何在网络上表示为字节流。
系统提供的绑定
WCF 包含一组系统提供的绑定，这些绑定旨在满足大多数应用程序要求和方案。下面的类表示系统提供的绑定的一些示例：
•	BasicHttpBinding：一个适于连接到符合 WS-I 基本配置文件 1.1 规范的 Web 服务（例如，ASP.NET Web 服务和基于 [ASMX] 的服务）的 HTTP 协议绑定。
•	WSHttpBinding：一个适于连接到符合 Web 服务规范协议的终结点的 HTTP 协议绑定。
•	NetNamedPipeBinding：将 .NET 二进制编码和组帧技术与 Windows 命名管道传输一起使用，以连接到同一计算机上的其他 WCF 终结点。
•	NetMsmqBinding：将 .NET 二进制编码和组帧技术与消息队列（也称为 MSMQ）一起使用，以创建与其他 WCF 终结点的排队消息连接。
有关说明，使用系统提供的绑定的完整列表请参阅系统提供的绑定。
自定义绑定
如果系统提供的绑定集合不具有某一服务应用程序所需的正确功能组合，则可以创建 CustomBinding 绑定。有关以下内容的详细信息元素CustomBinding绑定，请参阅 <customBinding >和自定义绑定。
使用绑定
使用绑定需要执行两个基本步骤：
1.	选择或定义绑定。最简单的方法就是选择一个系统提供的绑定并使用它的默认设置。您还可以选择一个系统提供的绑定，然后根据您的要求重新设置它的属性值。或者，您可以创建一个自定义绑定并根据需要设置每一个属性。
2.	创建使用此绑定的终结点。
代码和配置
您可以通过代码或配置来定义或配置绑定。例如，这两种方法不受所用绑定的类型的影响，无论您是使用系统提供的绑定还是使用 CustomBinding 绑定。通常，使用代码可使您在编译时对绑定的定义拥有完全的控制权。另一方面，使用配置允许系统管理员或 WCF 服务或客户端的用户更改绑定的参数。由于无法预测部署 WCF 应用程序的特定的计算机要求和网络状况，因而通常需要这种灵活性。从代码分隔绑定（和寻址）信息允许管理员无需重新编译或重新部署应用程序就可以更改绑定详细信息。请注意，如果在代码中定义绑定，该绑定将覆盖配置文件中所指定的任何基于配置的定义。有关这些方法的示例，请参见下面的主题：
•	如何： 承载 WCF 服务中托管的应用程序提供了在代码中创建绑定的示例。
•	如何： 配置客户端提供创建客户端使用配置的示例。



 
终结点创建概述
与所有通信Windows Communication Foundation (WCF)服务是通过终结点的服务。 终结点为客户端提供对 WCF 服务所提供的功能的访问权。 本节描述终结点的结构，并概述如何在配置和代码中定义终结点。
