# 一篇 服务端引擎核心设计

## 一章 ECS模型的设计

### 1.1 服务端ECS模型结构

Particle服务端的ECS模型基于传统ECS模型的结构进行改进，其模块结构如图1.1。

​                               

图1.1 ECS系统基础结构

Component为数据组件，用于定义玩法业务所需的各个数据结构，不包含业务逻辑。

Module为模块组件，用于定义各个玩法业务模块，包含该模块相关的业务逻辑。一个Module可以持有多个Component。

System为系统组件，用于定义各个玩法系统的运作方式。

GameObject为数据容器，本身没有数据和业务逻辑。GameObject可以持有多个Component、Module和System，根据其持有的内容决定不同的功能用途。

### 1.2 Component的存储结构及用法

Particle服务端Component部分的模块结构如图1.2所示。

 

图1.2 ECSComponent的模块结构

AComponentContainer是Component的容器类，由GameObject持有。AComponentContainer有两种实现，分别使用数组和哈希结构存储。其中数组结构查找性能更好，但是更占用内存空间。哈希结构则更省内存空间，但是查询效率相对低一些。

ECSComponentMapper负责为每个Component生成索引ID，相同类型的Component的索引ID相同。

ECSComponentHandler提供Component的操作接口。其它业务在使用Component的时候首先需要构造该Component的ECSComponentHandler，之后便可以通过该Handler获取组件数据。图1.3展示了ECSComponentHandler的构造方式，图1.4展示了ECSComponentHandler获取Componet的方式。

 

图1.3 ECSComponentHandler的构造方式

 

图1.4 ECSComponentHandler获取Componet的方式

 

### 1.3 Module的存储结构及用法

Particle服务端Module部分的模块结构如图1.5所示。

 

图1.5 Module的模块结构

与Component类似，ECSModule也有自己的容器类AModuleContainer，其实现同样有数组和哈希两种方案。

ECSModuleMaper负责为每个ECSModule生成索引ID，相同类型的Module的索引ID相同。ECSModuleHandler提供ECSModule的操作接口，其用法与Component类似。图1.5展示了ECSModuleHandler的构造方式，图1.6展示了ECSModuleHandler获取ECSModule的方式。

 

图1.5 ECSModuleHandler的构造方式

 

图1.6 ECSModuleHandler获取ECSModule的方式

ECSModule的子类需要实现requestComponents方法，用于申请其运行所需要的ECSComponent，当ECSModule被绑定至GameObject上时会自动检查该GameObject是否持有其所需的Component，如果没有则自动初始化对应的Component。具体绑定流程如图1.7所示。

 

图1.7 ECSModule的绑定流程

### 1.4 BehaviorModule的用法

BehaviorModule是一种特殊的ECSModule，它继承自ECSModule并同时实现了ECSComponent的接口，因此其既可以存储数据也可以包含业务逻辑。其结构如图1.8所示。

 

1.8 BehaviorModule的类图

BehaviorModule适用业务简单的场景，不需要业务模块定义复杂的组件之间的绑定关系，可以有效提高开发速度。

### 1.5 System的存储结构及用法

ECSSystem部分的模块结构如图1.9所示。

 

图1.9 ECSSystem的结构

ECSSystem的容器类为SystemContainerList，由于在Tick过程中遍历操作较多，因此容器类仅提供数组一种数据结构。

ECSSystemFactory负责构造ECSSystem，在实现过程中可以自由选择是否以单例形式构造。

ECSSystemManager记录了所有的ECSSystemFactory，负责根据GameObject的所持有的ECSModule类型构造所需要tick的System列表。

IntervalECSSystem是一种ECSSystem的特殊实现，提供低频率的Tick支持，提高整个系统的性能。

### 1.6 Particle服务端中ECS相关的业务

目前在Particle服务端中，Entity已经完全适配ECS系统，所有Entity相关的业务基本不去区分具体Entity的Class类型，只要持有所需模块即可执行业务。

Block和Item的原型适配了ECS系统，用于为原型添加自定义数据结构支持。

### 1.7 ECSModule的持久化

ECSModule持久化需要实现IStringSerialization接口，一般建议在单独的类中实现该接口，而不是和Module混合在一起。

实现后需要在SerializationTool中注册该接口，注册需要提供以下参数：

\1)    Key：对应存储数据时的key

\2)    IStringSerialization：对应存储过程中的序列化方式

\3)    ECSModuleClass：对应反序列化后的ECSModule类型

不同存储方式有着不同的ECSModule存储结构，其中最主要的是以Mongodb方式存储的ECSModule。该方式下ECSModule的数据存储在Document下的ecs字段中。



 

# 第二章 服务端线程模型设计

## 2.1 服务端调度器设计

Particle服务端的ProphetTaskService模块负责服务端业务执行机制的实现，包括：任务调度和线程池两部分功能。

### 2.1.1 调度器的实现

调度器负责延迟或周期任务的管理。其模块结构如图2.1所示：

 

图2.1

IWorkThread和IScheduleThread提供了丰富的调度接口用于提交即时任务、延迟任务和周期任务。其调度相关的接口列表如表2.1所示：

图2.1 调度器任务提交接口

| 名称                  | 用途                                               |
| --------------------- | -------------------------------------------------- |
| scheduleSimpleTask    | 基础任务提交接口，用于提交一个即时执行任务         |
| scheduleRealtimeTask  | 实时任务提交接口，用于提交一个非紧急的即时执行任务 |
| scheduleDelayTask     | 延迟任务提交接口，用于提交一个延迟执行的任务       |
| scheduleRepeatingTask | 周期任务提交接口，用于提交一个周期执行的任务       |

为了更好的应对不同场景下的调度需求，Particle服务端内实现了五种不同类型调度线程的实现：

\1)    ScheduledThread

l 服务端自己实现的调度机制，性能较差，主要用于调试

\2)    TimerThread和Thimer2Thread

l 基于ScheduledThreadPool实现的调度机制

l 两种实现在周期任务的实现机制有区别

l 插入、删除操作的复杂度为log(n)

\3)    TimerWheel

l 基于3级时间轮设计实现了一个调度器

l 插入、删除的效率都是O(1)级别

\4)    TimerMonitorThread

l 本身不提供调度功能，需嵌套一个非TimerMonitorThread的调度器

l 对于提交的任务会额外封装一层，用于需要监控各个task执行时间

### 2.1.2 调度任务的结构

业务逻辑提交调度任务后，该任务会被封装成一个调度系统内部使用的Task，用于记录调度相关的信息。调度Task的结构如图2.2所示：

 

图2.2 调度任务的结构

\1)    ExecutableTask继承了Runnable，是调度任务的基础接口；

\2)    SimpleTask是调度任务的基础实现，记录了调度任务的名称、任务实现、执行回调。在任务执行过程中更新任务执行状态，如果在任务执行发生异常，则记录异常信息;

\3)    MonitorTask是监控任务，记录了当前任务的执行时间、延迟等信息。在构造时需要提供另一个调度任务;

\4)    RealtimeTask继承自SimpleTask，负责实时类型的调度任务，该任务内部记录了任务的提交时间和有效期，在任务执行前会检查该任务是否已经过期，常用于玩家移动操作的处理;

\5)    AbstractScheduledTask是支持调度功能任务的基类，继承自SimpleTask;

\6)    CancellableTask提供了任务取消接口，用于取消还未执行的调度任务;

\7)    DelayTask继承自CancellableTask，提供延迟任务执行的实现;

\8)    RepeatingTask继承自CancellableTask，提供周期任务执行的实现。

### 2.1.3 自定义调度流程

在一些场景下业务需要使用CompletableFuture做一些复杂的调度管理。在服务端的实现中，没有为IScheduledThread添加Executor接口支持。开发者需要主动构造ScheduledExecutor来获得Executor的接口支持，这么做的目的在于为提交的任务提供名称标记功能，便于分析所有运行的任务情况。

## 2.2 服务端线程池设计

Particle服务端使用单线程结构执行游戏业务逻辑，有多种不同类型的线程池配合业务线程的执行，具体如图2.3所示。

 

图2.3 线程池业务结构

可以看出，服务端内主要有Level、Node和Async三类不同的线程池，其用途如表2.1所示。

表2.1 Particle服务端内的线程池

| 名称                 | 用途                                                         |
| -------------------- | ------------------------------------------------------------ |
| NodeScheduleThreads  | 基于玩家进行任务调度的线程池，负责玩家业务逻辑处理           |
| LevelScheduleThreads | 基于游戏场景进行调度的线程池，负责执行游戏业务逻辑的执行     |
| AsyncScheduleThreads | 基于负载均衡策略调度的线程池，负责计算复杂度高或IO阻塞逻辑的执行 |

为了提供更通用的调度机制，所有线程池均提供完整的调度功能支持，但是不同类型线程池的调度策略各有区别，详细内容可以查看不同线程的实现细节。

### 2.2.1 Node线程池的实现

Node线程池是一个基于玩家进行任务调度的线程池，适用于高吞吐量的场景，且能够保证相同玩家的任务以串行方式执行。在Particle服务端中Node线程主要处理仅与玩家相关的游戏逻辑，如“数据包处理”。

业务逻辑可以通过NodeScheduleService获取Node线程池中的线程，该Service是单例结构，可以通过调用getInstance()直接获取。获得线程池实例后可以调用getThread接口申请线程，该接口需要提供玩家的int类型的标识符，目前服务端内统一使用玩家InetSocketAddress的hash code作为标识符。Node线程池中的每个线程均有其自己的调度器，且这些调度器与其调度的任务在同一个线程中运行。

NodeScheduleService内部持有IScheduleThread类型的数组，在分配线程时根据标识符的值计算具体分配的线程，目前服务端内的实现较简单，仅为一个取余操作。

### 2.2.2 Level线程池的创建与使用

Level线程池负责玩法逻辑的运行，每个游戏内的场景均会绑定一个Level线程，多个场景可以共享Level线程，也可以持有各自独立的Level线程。单个场景内的逻辑一定运行在同一个Level线程上，这保证游戏逻辑以单线程方式运行。

业务逻辑可以通过LevelScheduleService注册或查询指定场景的Level线程。注册或查询Level线程均需要提供一个String类型的LevelID用于区分不同的场景。Level线程池中的Level线程均有其自己的调度器，且调度器的逻辑与业务逻辑运行在同一个线程上，保证当线程负载过高导致线程阻塞时，相关任务延期执行，避免导致持续拥堵。

### 2.2.3 Async线程池的创建与使用

异步线程负责IO或其它耗时较久的操作，通常运用与运行存档加载、数据库查询等操作。每个服务端只有一个异步线程池。

业务逻辑可以通过AsyncScheduleService获得异步线程。在端内的实现中，获得的异步线程并不是单个线程，而是进行了进一步封装的调度器，其内部有一个调度线程和多个执行线程。异步线程的调度器逻辑和业务逻辑在不同的线程上。有一个专门的调度线程负责调度。

异步线程池在提交任务的时候可选是否identified信息，如果提交该信息则相同identified的任务会在同一个线程执行，否则会挑选队列中任务数量最少的线程执行。

# 第三章 服务端AOI系统

## 3.1 AOI系统算法原理

Particle服务端使用网格AOI算法，该算法将世界划分成16*16的区域，

在AOI世界中存在订阅者广播者两种对象，其各自均有订阅和广播范围。

## 3.2 AOI系统模块结构设计

在AOI系统中有三个模块：

\1)    场景与节点模块，场景与游戏中的世界相对应，负责记录游戏世界中的各个对象的位置关系，在场景中世界会按照16*16区域的网格划分，每个网格就是一个订阅节点。节点记录了其对应区域内的订阅信息。

\2)    订阅模块，订阅模块可以订阅场景中的节点，订阅后可以获得节点中对象的各种信息。订阅模块会记录当前已经订阅的节点信息，并在玩家移动过程中持续更新

\3)    广播模块，负责向订阅者广播消息。广播模块会根据其所在的区域与广播范围生成广播列表，在发包过程中直接向列表中的玩家广播数据。在广播者移动过程中，会持续更新广播列表。

## 3.3 AOI系统的接入结构

目前AOI系统已经接入ECS系统，因此接入玩法业务只需要绑定对应的module就可以接入AOI。

\1)    GridBinderModule，该模块是AOI系统的底层模块，用于记录当前GameObject所在的网格。

\2)    SubscriberModule，该模块是AOI系统的订阅模块，提供订阅相关的接口操作。订阅模块持有的SubscriptComponent继承至Subscriber。Subscriber中记录了当前订阅的场景、订阅者所在节点、订阅节点列表、视野半径和通信地址这几个参数。其中视野半径分加载半径和卸载半径两个参数，来实现双阈值加载和卸载功能。

\3)    BroadcastModule，该模块是AOI系统的广播模块，提供广播操作的相关接口。广播模块持有的BroadcastComponent继承至Broadcaster。Broadcaster中记录了当前广播者的广播列表，广播者添加、移除的回调处理、以及广播列表白名单。白名单用于过滤广播列表，实现玩家只能看到指定GameObject的功能。

## 3.4 AOI系统的刷新机制

AOI系统的刷新流程包括绑定节点刷新、订阅列表刷新、广播列表刷新、订阅节点TTL刷新四部分。

\1)    绑定节点刷新的逻辑在GridBinderUpdateSystemFactory中实现，绑定GridBinderModule模块的GameObject会启动刷新操作，定期检查该GameObject是否在网格之间移动，并更新其所在的网格信息。

\2)    订阅列表刷新逻辑在SubscriberUpdateSystemFactory中实现，绑定GridBinderModule和SubscriberModule的GameObject会定期检查当前订阅的中心节点是否为绑定节点，如果不一样则重新计算订阅节点。

\3)    广播列表刷新逻辑在BroadcastUpdateSystemFactory中实现，绑定GridBinderModule和BroadcastModule的GameObject会定期检查当前广播位置是否为绑定节点，如果不一样则重新计算广播列表。广播节点还有一套定时刷新机制，即使GameObject没有移动，也会刷新其广播列表，应对其它GameObject移动进入自己的广播区间的情况。

\4)    订阅节点TTL刷新逻辑在GridKeepAliveSystemFactory中实现，该部分逻辑主要用于判断每个订阅节点是否还有订阅者，如果长时间没有订阅者则回收该节点，并回调通知该节点内的GameObject。

## 3.5 白名单用法

AOI系统支持为广播者添加白名单，实现特殊的可见列表管理操作。通过调用WhiteListService的接口开启白名单过滤并添加订阅者，开启后广播者在刷新广播列表时会排除不在列表内的玩家。

 



 

# **第二篇 服务端玩法引擎设计**

# 第四章 服务端物理引擎

## 4.1 服务端物理引擎模块结构

Particle服务端采用自己实现的一套物理引擎，负责服务端内世界中物体的碰撞检测和重力、摩擦力、浮力的模拟。其模块结构如图4.1所示。

 

图4.1 物理引擎的模块结构

任何需要接入物理引擎的Entity都需要绑定RigibodyModule，并在BoxColliderModule或PointColliderModule中任选一个作为碰撞箱类型。物理引擎会根据该Entity绑定的碰撞箱类型决定其计算方式。

### 4.1.1 RigibodyModule 刚体模块

在该模块中定义了重力、是否可以移动以及关联Entity信息。为了计算方便在该模块中的gravity参数实际存储的是受重力影响下Entity每帧的位移。业务逻辑可以通过PhysicalService修改重力参数或关闭重力。

关联Entity信息类似于传统物理引擎的关节，基础的Entity移动会带动其关联的Entity一起移动，主要应用于启程场景。但是由于我的世界的玩法特点，该部分逻辑并不处理Entity朝向变化带动其关联Entity的变化。

### 4.1.2 BoxColliderModule AABB碰撞箱模块

该模块定义了Entity的AABB碰撞箱信息，并记录Entity的受力情况、与方块的碰撞情况、最后一次的位置信息等。

BoxCollider可以和其它BoxCollider、PointerCollider或场景方块进行碰撞检测，其具体实现在EntityColliderDetectTool中。持有BoxCollider的Entity会使用BoxPhysicalSystemFactory进行物理模拟，其流程如图4.2所示：

 

图4.2 AABB碰撞就箱的物理模拟计算流程

### 4.1.3 PointColliderModule 质点碰撞箱模块

质点碰撞箱是一种特殊的碰撞模型，用于为掉落物、抛射物提供碰撞检测支持，可以大幅减少碰撞检测所需要的计算开销。

PointColliderModule的可以和BoxCollider或场景方块进行碰撞检测，PointColliderModule之间不进行碰撞检测（毕竟没有体积）。持有PointColliderModule的Entity会使用PointPhysicalSystemFactory进行物理模拟，其流程如图4.3所示：

 

图4.3 PointCollider碰撞箱的物理模拟计算流程

### 4.1.4 VoxelCollider 体素碰撞箱

体素碰撞箱是一种特殊的碰撞箱，主要用于为环境中的方块提供碰撞支持。体素碰撞箱并没有专门的数据结构定义，在涉及环境的碰撞检测中会使用方块信息作为体素碰撞箱的数据进行碰撞计算。

## 4.2 服务端物理相关算法与原理

碰撞检测算法用于判断服务端内给定两个GameObject的碰撞情况，Particle服务端支持采样检测算法和射线检测算法，分别针对低速和高速的检测场景。通过设置BoxColliderModule或PointColliderModule的detectAlgorithm来修改碰撞检测所使用的检测算法。

### 4.2.1 采样检测算法

采样检测是一种非常通用且高效的检测算法，该算法通过对物理的移动过程进行插帧采样判断是否存在重叠的刚体，实现物理引擎的检测。

在Particle服务端中，BoxCollider之间、BoxCollider和PointCollider、BoxCollider和VoxelCollider、PointCollider和VoxelCollider的碰撞检测均支持采样碰撞检测算法，默认按一个单位距离进行插帧采样。

### 4.2.2 射线检测算法

射线检测通过计算物体位移向量与其它碰撞箱的相交情况判断是否发送碰撞。射线检测计算开销较大，但是能够对高速移动的物体进行碰撞检测（如：子弹、弓箭的检测场景）。

在Particle服务端中，BoxCollider之间、BoxCollider和PointCollider的碰撞检测支持射线检测算法。

## 4.3 碰撞处理

Particle服务端提供了一套碰撞处理机制，业务逻辑可以通过给目标Entity绑定EntityColliderCallbackModule并注册回调算法以定制碰撞发生后的处理逻辑。

碰撞处理分与Entity碰撞和与场景碰撞两种情况。

\1)    与Entity发送碰撞后，物理引擎回调onColliderWithEntity方法，并传递碰撞的Entity对象；

\2)    与环境发送碰撞后，物理引擎回调onColliderWithBlock方法，并传递碰撞位置。

需要注意的是，与Entity发送碰撞并不会影响当前GameObject的位置，但是与环境发送碰撞后，物理引擎会将GameObject移动至碰撞发生位置，不允许穿透方块。如果GameObject已经在方块中，则已经碰撞的方块不再参与碰撞检测算法。

## 4.4 客户端的移动补偿机制**（该部分内容基于对客户端行为的推测）**

在Particle服务端中，移动数据以每秒10帧的频率发送，借助客户端的移动补偿机制来获得超过该帧率的游戏体验。经过测试整理，客户端的移动补偿策略主要有两种方案。

\1)    延迟移动。延迟移动主要应用与玩家、生物、抛射物的运动场景，在收到移动包后客户端会延迟一小段时间再移动该Entity，移动过程中对GameObject进行插帧。需要注意的是，服务端同步位置的频率不能小于10帧/秒，否则客户端就会出现卡顿的情况。

\2)    运动预测。运动预测主要应用与掉落物，在这套机制下客户端会根据掉落物的速度、重力情况自己计算掉落物下一帧的位置，在收到服务端下一个位置包后修正掉落物的位置。需要注意的是，服务端需要保证物体停止后同步一次速度信息，否则客户端会自己计算物体的新位置，导致服务端与客户端信息不同步。

 

 

 



 

# 第五章 服务端事件系统设计

## 5.1 服务端事件系统的结构

事件系统是一种服务端内供第三方玩法接入执行的触发机制。第三方玩法在服务端启动时注册事件处理器，业务逻辑在执行过程中触发预先定义的关联事件，执行对应的事件处理器。

事件系统解决了业务逻辑开发过程的依赖问题，服务端本身只需要考虑最基础的业务流程，将事件触发点埋好。业务功能在加载时，自动注册到埋点位置。

在Particle服务端中的事件结构如图5.1所示。

 

图5.1 事件系统的结构

\1)    BaseEvent是基础事件，提供了事件执行所需的基础接口；

\2)    CancellableEvent是可取消事件，提供取消接口用于拦截其相关的业务流程，并提供取消回调的相关接口处理。需要注意的是，业务逻辑不一定实现了取消功能，需要检查代码查看；

\3)    LevelEvent是世界中各种事件实现的基类，缓存了其所在的世界引用； 

\4)    LevelPlayerEvent是玩家相关事件的基类，缓存了玩家的引用；

\5)    LevelEntityEvent是生物相关事件的基类，缓存了生物的引用。

## 5.2 服务端事件系统的调度机制

### 5.2.1 事件处理器

事件处理器由第三方玩法实现，可以将自己的逻辑插入服务端预先埋点的位置，在原有逻辑的基础上补充新的业务逻辑，或拦截修改原业务逻辑的执行流程。Particle服务端事件处理器的结构如图5.2所示：

 

图5.2 事件处理器的结构

\1)    EventHandle是事件处理器的基础接口，没有实际成员变量与方法；

\2)    PacketEventHandle用于处理玩家发送的游戏指令，在Particle服务端中有ServerPacketHandle、PlayerPacketHandle和ProcessStream两种实现。

l ServerPacketHandle是一种通用的数据包处理器，适用于没有玩家会话时的数据包处理；

l PlayerPacketHandle是ServerPacketHandle的子类，处理前会通过网络地址获取玩家对象引用，便于玩家业务逻辑处理；

l ProcessStream是一种特殊的处理器，实验一些新特性。

\3)    LevelEventHandle用于处理世界中的事件，是传统意义上的事件处理器。在Particle服务端中LevelEventHandle的声明和注册需要提供三个属性：

l 绑定事件ID，用于标识该处理器希望处理的事件；

l 事件处理逻辑，用于事件发生时回调处理；

l 处理器优先级，用于声明处理先后次序。一般校验逻辑的优先级要设置高一些，监控或数据缓存逻辑的优先级要设置低一些。

### 5.2.2 事件调度器

事件调度器提供了事件触发接口，并在事件触发后查找并执行对应的事件处理器。调度器有两个模块

\1)    事件路由表，用于记录每个事件对应的处理器

\2)    事件触发器，用于提供事件触发接口

### 5.2.3 事件处理流程

在服务端内，业务逻辑可以调用事件触发器的接口触发事件，其处理流程如下：

\1)    事件路由寻找该事件对应的处理器列表，如果没有找到则按照事件通过处理，直接执行后续的业务逻辑

\2)    依次执行事件处理器列表中每一个处理器，如果有处理器取消事件执行，则中止后面处理器的执行并执行事件取消逻辑，回滚该事件的相关数据

\3)    如果事件处理器全部执行完毕且没有取消，则继续执行后续的业务逻辑

 

图5.2 事件的处理流程

### 5.2.4 事件处理的线程模型

Spigot服务端（基于Java版官方服务端改进的第三方服务端）本身的调度器并不检测事件的执行线程，事件处理逻辑在事件触发时所在的线程执行。

在Particle服务端中提供了一种异步事件触发机制，为异步线程提交事件提供支持。具体执行流程如图5.3所示。

 

图5.3 事件触发流程

\1)    在事件触发后，首先检查该事件是否绑定Level，如果没有绑定则将该事件认为异常事件，回调执行onEventNotExecuted和onEventCancelled接口，并标记该事件为Cancel状态；

\2)    获取该事件注册的处理器，如无处理器则回调执行onEventNotExecuted和afterEventExecuted两个方法，并标记该事件为Cancel状态；

\3)    检查当前线程是否为事件的处理线程，如果不一致则会切换到对应的线程执行该事件的处理逻辑。由于切换线程后业务流程不再以线性执行，该模式下事件后续的处理逻辑需要封装在回调函数中，由Particle服务端负责调度执行；

\4)    依次执行该事件注册的处理器，如果任何一个处理器将事件取消，则中断剩余处理器执行，执行onEventCancelled方法，并标记该事件为Cancel状态；

\5)    如果所有处理器均执行完毕且事件不处于Cancel状态，则回调执行afterEventExecuted方法；

\6)    统计事件执行次数与时间。

 

 

 

 



 

# 第六章 游戏数据的持久化机制           

## 6.1 Particle服务端持久化功能简介

在Particle服务端中提供了世界数据和GameObject数据（Entity数据）的持久化功能，支持文件、Mongodb两种存档方式。线上版本使用Mongodb作为持久化数据管理工具，通过配置MongoWorld可以修改存档数据库、存档范围、分布式锁等数据。

## 6.2 场景数据的加载

在Particle服务端中，LevelProvider负责提供区块的读取与保存接口，LevelProviderMapper负责为区块(Chunk)分配LevelProvider。具体到逻辑实现，每个世界(Level)均会关联一个LevelProviderMapper作为其场景的数据源。区块(Chunk)加载过程中会通过LevelProviderMapper申请LevelProvider与其绑定，提供区块的持久化逻辑，其结构如图6.1所示。

 

6.1 LevelProvider的结构

如果场景中区块没有重载逻辑且存储方式一致，那么场景中区块可以共用同一个LevelProvider。这种情况下可以将LevelProviderMapper和LevelProvider实现在一个类中以降低模块复杂度，每次分配区块时LevelProviderMapper返回自己即可。

### 6.2.1 LevelProviderMap的结构

LevelProviderMapper负责为每个区块分配其绑定的LevelProvider，其结构如图6.2所示。

 

图6.2 LevelProviderMapper模块结构

LevelProviderMapper有6种实现：

\1)    CombineXZLevelProviderMapper本身没有逻辑，也没有自己的LevelProvider的实现。其功能是将两个其它的LevelProviderMapper按照x坐标和z坐标组合起来，不同区域使用不同的LevelProviderMapper；

\2)    CombineYLevelProviderMapper与CombineXZLevelProviderMapper的实现类似，不过是y坐标去组合不同的LevelProvider；

\3)    Id4PlayerChunkProvider是一种基于Mongodb实现的区块存储机制，支持为不同玩家绑定独立的世界，用于家园或工会场景。该Provider同时实现了LevelProviderMapper，为Chunk分配LevelProvider时返回自己；

\4)    FileChunkProvider是区块存储的文件版本，使用mca格式的区块文件；

\5)    MongoChunkProvider是区块存储的Mongodb版本，使用自定义的存储格式；

\6)    MongoChunkSeparateProvider是区块存储的Mongodb版本，其与MongoChunkProvider的区别在于TileEntity存储在单独的库中。

### 6.2.1 LevelProvider的结构

LevelProvider负责具体的区块存储操作，其结构如图6.3所示。

 

图6.3 LevelProvider模块结构

LevelProvider有5中版本是和LevelProviderMapper实现在一起的，其用法可以参考LevelProviderMapper部分。除此之外还有两种实现：

\1)    CombineLevelProvider，用于存储混合区块场景下区块的对于信息；

\2)    EmptyChunkProvider，用于需要空区块且不存储的场景。

## 6.3 GameObject存储机制（Mongodb实现）

GameObject数据包括玩家数据和世界中生物数据，由于Particle服务端使用ECS模型作为生物的基础结构，因此不同生物的属性数据可以使用相似存储结构完成序列化操作。

### 6.3.1 GameObject存储数据结构

GameObject的序列化数据结构由EntityID和Entity属性信息构成，EntityID是存档的索引属性，Entity属性是Entity持有的ECS Module所包含的属性数据。

GameObject序列化最主要的场景为玩家数据的存储，表6.1展示了玩家存档结构。

表6.1玩家存档结构

| 名称   | 用途                           |
| ------ | ------------------------------ |
| uuid   | 玩家的uuid                     |
| name   | 玩家最后一次登录使用的角色名称 |
| ecs    | 玩家的属性数据                 |
| locker | 存档分布式锁                   |

可以看出，玩家存档的EntityID使用uuid和name两个字段，uuid是业务逻辑使用的索引，name用于运营操作查询。需要注意的是name字段在玩家改名后第一次登录时更新，因此不一定准确。图6.4展示了一条Mongodb的玩家存档记录。

 

图 6.4 玩家存档结构

在世界数据持久化过程中，TileEntity数据也会被存储进Mongodb。目前TileEntity的存储有两种方案：

\1)    与方块数据存储在同一条Mongodb记录中；

\2)    存储在单独的Mongodb collection中；

目前线上版本采用第二种方案，表6.2展示了该方案下的存档结构。

表6.2 TileEntity的存档结构

| 名称      | 用途                                 |
| --------- | ------------------------------------ |
| index     | TileEntity所在区块的索引             |
| Subindex  | TileEntity在区块内部的索引           |
| ecs       | TileEntity的属性数据                 |
| signature | 该条记录的签名，用于世界自动重置使用 |
| v         | 该条记录的存储格式版本号             |
| x         | TileEntity在区块内的x坐标            |
| y         | TileEntity在区块内的y坐标            |
| z         | TileEntity在区块内的z坐标            |
| locker    | 存档分布式锁                         |

可以看出，TileEntity存档的EntityID使用index和subindex两个字段，不过与玩家存档不同的是TileEntity需要两个EntityID配合在一起使用才能确认唯一的实体。图6.5展示了一条TileEntity的存档记录。

 

图 6.5 TileEntity的存档结构

### 6.3.2 GameObject序列化流程

GameObject的序列化过程中会构造包含EntityID和Entity属性的Document，将支持序列化的Module数据填充至Document中。反序列化过程会读取Document中的数据并填充至Entity所持有的Module中。

序列化过程使用SerializationTool处理GameObject所持有的Module数据，需要持久化的Module需实现IStringSerializtion接口中序列化方法，并在SerializationTool注册该实现，如图6.6所示。保存逻辑可以调用SerializationTool的接口，检查所有实现了IStringSerialization的Module，并调用序列化逻辑获取持久化数据。

 

图6.6 SerializationTool的结构

出于降低日后维护成本的考虑，建议将IStringSerializtion的持久化逻辑实现在单独的类中，而不是与Module逻辑放在一起。

## 6.4 世界数据存储机制（Mongodb实现）

根据不同LevelProvider，其存储格式也有所区别，但是其大体结构是类似的。以线上版本使用的LevelProvider为例，表6.3展示了世界数据的存档结构。

表6.3 世界数据的存档结构

| 名称         | 用途                                         |
| ------------ | -------------------------------------------- |
| index        | 区块索引                                     |
| Entities     | 区块中的生物，实际不存储                     |
| TileEntities | 区块中的方块生物（仅用于老版本区块存储实现） |
| biomColors   | 生物群系信息                                 |
| extraData    | 对应原版存档的预留字段，未使用               |
| heightMap    | 对应原版存档的高度图，未使用                 |
| sections     | 区块中方块数据                               |
| signature    | 该条记录的签名，用于世界自动重置使用         |
| v            | 存档格式版本号                               |
| xPos         | 区块的x坐标                                  |
| zPos         | 区块的z坐标                                  |
| locker       | 存档分布式锁                                 |

## 6.5 存档的线程管理

### 6.5.1 玩家存档的线程管理

Particle服务端采用异步存档加载机制，在收到玩家登录包后提交存档加载任务至IO线程，加载过程中玩家处于未登录的状态，客户端停留在登录界面。玩家存档加载成功后会提交登录任务至主线程，执行玩家登录操作。存档加载流程如图6.7所示。

 

图6.7 存档加载流程

玩家存档保存分同步和异步两种情况：

\1)    异步情况主要针对服务端定时存档场景，在玩家的Tick过程中会判断该玩家上次存档时间是否超过阈值，如果超过则提交一个异步存档任务。

\2)    同步情况主要针对玩家退出时的存档场景，在引擎开发早期为避免关服时异步存档保存流程出现问题采用了同步存档的方案，后来因未发现性能问题就没有升级改进。

### 6.5.2 区块存档的线程管理

区块存档的存取由专门的IO线程负责，使用Reactor模型来分发存取任务以解决相同位置区块连续存储时的数据一致性问题。其存档场景有三种情况：

\1)    在AOI系统创建新的订阅节点时提交区块读取任务至IO线程加载区块；

\2)    在AOI节点回收时对区块执行snapshot操作，并提交区块保存任务至IO线程保存区块。

\3)    当关服流程启动时对区块执行snapshot操作，并直接在主线程执行区块保存任务。该场景下IO线程不再接受新的任务提交，并在已有任务执行完毕后自己关闭线程。

## 6.6 存档的分布式锁

由于Particle服务端的部署采用分布式架构，同一个玩家的存档可以被任意一个服务器加载，因此需要一个分布式锁来保证存档数据的可靠性，避免同一个存档被多台服务器重复加载。

Particle服务端采用在存档中插入一个冗余字段，通过该字段记录存档的使用状态信息。其结构如表6.4所示：

表6.4 存档分布式锁结构

| 名称      | 用途                                                         |
| --------- | ------------------------------------------------------------ |
| own       | 服务器的标识符，需要每个服务器的标识符保持不变，以保证分布式锁具备重入机制 |
| usage     | 表明该锁的用途，供出现问题时调试                             |
| timestamp | 标记该锁的最后一次更新时间，用于锁的过期检测                 |

 



 

# 第七章 服务端Tick模块设计

## 7.1 服务端tick的简介

服务端tick服务负责驱动世界中每个Entity的运转，默认所有Spawn进世界的Entity均会执行Tick操作。Particle服务端针对不同类型的生物实现了不同的Tick机制，以提高服务端的性能与承载能力。

## 7.2 区块的Tick流程

在Level注册成功后，会向Level绑定的线程提交一个周期任务用于执行tick逻辑，该任务的执行频率根据LevelSetting中的配置来定。需要注意的是，当使用Time2Thread时提交周期任务必须使用scheduleWithFixedDelay，保证当服务端卡顿时Tick频率会自适应下降，而不是保证配置频率，导致卡顿无法恢复

 

图7.1 区块的tick流程

在Tick过程中会遍历地图中所有的已加载区块，并对区块内的掉落物、方块生物、怪物、npc、抛射物、玩家和订阅节点执行Tick操作，具体流程如图7.1所示。Tick过程中不同类型的生物有不同的处理机制。

### 7.2.1 高优先级Tick

高优先级Tick针对玩家、怪物、npc和抛射物，服务端每次Tick均会执行这些类型生物的Tick逻辑，以保证玩家游戏体验的流畅程度。

另外在玩家的tick流程中，还会检查玩家的上次存档时间，如果存档时间距离当前时间的差值超过阈值，则会提交存档保存任务。

### 7.2.2 中优先级Tick

中优先级Tick针对掉落物，服务端每2tick执行一次该级别生物的tick逻辑。因为掉落物逻辑简单，可以降低Tick执行频率以提高性能。

### 7.2.3 低优先级Tick

低优先级Tick针对方块生物，服务端每4tick执行一次该级别生物的tick逻辑。方块生物均不会移动，以较低频率执行Tick操作可以在不影响玩家体验的情况下有效提升服务端性能。

由于区块中可能存在大量方块生物（农场、流水等），区块每次tick最多执行15个方块生物的Tick逻辑避免个别区块卡服。如果没有tick完区块内所有的方块生物，则会放到下一个tick继续执行。Tick完所有生物后会检查是否需要重新生成一份方块列表。

### 7.2.4 订阅节点的tick

订阅节点的tick是一个单独实现的特殊流程，其主要目的在于检查订阅节点是否还有订阅者，如果空闲时间超过阈值，则回收该订阅节点。

虽然订阅节点的逻辑是固定的，但是其实现仍然按照ECS模型的标准接入，因此也可以插入自定义逻辑。

## 7.3 区块Tick列表的增量更新机制

在Tick过程中，可能因为Entity死亡等原因需要执行增加或移除Entity的操作，如果直接操作Tick列表会导致出现ConcurrentModifiedException，为了解决这个问题，Tick列表采取增量更新的机制，该机制由ChunkEntityCollection实现。该机制下，Entity会存放两份列表：

\1)    存储列表：采用HashMap结构，记录当前区块内的Entity情况

\2)    迭代列表：采用ArrayList结构，用于提供区块内Entity的迭代支持。在获取迭代列表的过程中会检查当前缓存的迭代列表是否失效，如果失效则重新生成一份并缓存。这保证迭代列表不不存在增加或删除操作，tick中新增或移除的Entity会在下一tick生效（方块生物需要在下一次tick列表重新构造时生效）；



 

# 第八章 服务端AI与寻路算法设计

## 8.1 行为树的功能

Particle的行为树系统负责服务端内生物、宠物的行为支持。**Particle****行为树的实现结构与标准的行为树有一定差异**，主要是针对行为树的通用性和灵活性做出改进。

## 8.2 行为树的实现结构

Particle服务端采用双层行为树结构。决策层在生物未绑定行为子树时执行，负责决定生物接下来准备做的事情与目标，并切换至对应的行为子树。行为层在生物绑定行为子树后执行，负责操作生物完成决策目标。行为层每次从根节点开始，与传统的行为树有区别。

### 8.2.1 行为树的节点

Particle的行为树的节点均使用单例结构，因此不能在节点中存储状态信息。为了提高开发速度，Particle的行为是没有做类似Unity的装饰器节点和ConditionAbroad机制，其装饰器节点由其它节点代替，ConditionAbroad由各个子树在每次Tick过程中自己判断处理。

Particle的行为树支持以下类型的节点：

\1)    Action（动作节点），用于实现Entity的一个行为操作，如：查找敌人、向目标移动等；

\2)    Condition（判断节点），其结构与Action节点类似，专门用于执行判断逻辑；

\3)    Branch（分支节点），用于定义行为树的执行流程，支持选择执行、顺序执行等标准行为树常用的节点。

## 8.3 行为树的子树类型

Particle服务端中有六种子树

\1)    决策子树，用于对周围的环境进行判断，并决定进一步操作使用的子树。当AI激活的行为子树时执行。由于涉及扫描地图操作，决策子树的执行间隔由强制限制。每个需要AI的生物 必须指定一个决策子树；

\2)    行为子树，用于执行AI的具体行为，由决策子树配置，每Tick从根节点执行一遍；

\3)    交互子树，用于处理被交互时的行为，当被其它生物交互时执行一次；

\4)    攻击子树，用于处理被攻击时的行为，当被其它生物攻击时执行一次；

\5)    死亡子树，用于处理生物即将死亡时的行为，在生物死亡前执行一次；

\6)    消息子树，用于处理其它生物发来的消息，当收到其它生物消息时执行一次。

## 8.4 行为树的配置

Particle服务端使用XML格式的配置行为树，在服务端启动时读取。其节点结构配置如图8.1所示：

 

图8.1 行为树的配置举例

在配置文件中有三种节点标签：

l 根标签，用于声明该行为树的子类型，如Decision代表该行为树是一颗决策树。

l 节点标签，用于申明具体的行为节点，其中branch代表枝节点，leaf代表叶节点。枝节点的具体实现由Type属性声明。

l 配置标签，用于定义节点的相关配置，需配合节点实现使用。

## 8.5 行为树的接入

Particle服务端的行为树使用ECS模型设计，只需要为Entity绑定EntityDecisionModule并配置基础决策子树就可以使用。该流程也可以通过调用EntityDecisionService的updateDecision方法实现。

## 8.6 黑板

由于行为树节点是单例结构，需要黑板存储行为树计算所需要的变量数据。

Particle服务端的黑板根据其生命周期有三种类型。

l 决策层黑板，每颗决策子树均有一个黑板，生物之间共享，用于在决策子树创建时预定义一些配置；

l 行为层黑板，每颗行为子树均有一个黑板，生物之间共享，用于在行为子树创建时预定义一些配置；

l 生物层黑板，每个Entity均持有一个属于自己的黑板，用于记录自己在决策过程中的各种状态信息。

行为树在决策过程中查找知识点时，按照生物层黑板、行为层黑板、决策层黑板的顺序查找，如找到结果就立刻返回。

## 8.7 生物寻路

在生存服中AI寻路操作会占用大量服务端性能，为了解决这个问题，Particle服务端使用Navigation Mesh(导航网格)寻路算法。

### 8.7.1 导航网格的生成

Particle服务端的导航网格基于Raycast算法简化而来，使用矩形作为导航网格的基础单元，这样做的原因有三点：

\1)    从效果上来看，使用矩形作为当行网格更符合地形结构，相比三角形的导航网格所需数量更少；

\2)    从算法复杂度上看，矩形导航网格可直接基于方块数据计算，不需要再生成凸多边形等一系列操作，计算效率更高；

\3)    从开发难度上看，矩形导航网格计算和存储更加简单，不需要占用太多的开发时间，性价比更高。

导航网格的生成流程如下：

\1)    计算地面平面区域的联通情况，将地面划分成由矩形组成的区域

\2)    计算矩形的联通情况，生成一个双向连通图并缓存。

\3)    查找寻路起点和终点所在的矩形，搜索两个矩形之间的最短路径。

\4)    根据计算出的最短路径计算生物移动的移动路径。

生成效果如图8.2所示。

 

图8.2 导航网格的生成效果

### 8.7.2 基于导航网格的寻路算法

在获得导航网格后，我们就可以基于A*算法搜索生物的移动路径。生成效果如图8.3所示，左边白色方块为寻路起点，右边金色方块为寻路终点，中间半透明方块为搜索到的NavMesh，蓝色方块为移动路径点。

 

图8.3 寻路路径生成效果

 



 

# **第三篇 服务端玩法模块设计**

# 第九章 生物相关系统设计

## 9.1 生物简述

在我的世界基岩版中，共有“玩家”、“掉落物”、“抛射物”、“怪物”、“方块生物”五种生物。不同生物的刷新、移除机制均不相同。Particle服务端针对不同类型的生物定义了基础的类型实现，如图9.1所示。

 

图9.1 不同生物类型的实现

由于Particle服务端用ECS模型来管理生物，对于业务逻辑来说不需要关注生物类型的区分，因此在功能的开发中不建议使用具体的生物类型，而统一使用Entity进行操作。生物类型仅在服务端底层记录一些关键数据时使用。

## 9.2 生物创建

Particle服务端中针对不同类型的生物分别提供了一套创建与管理接口。

\1)    PlayerService提供了针对玩家的创建与管理接口，通常情况下由服务端在玩家登录时调用并创建。

\2)    ItemEntityService提供了针对掉落物的创建与管理接口，必须提供掉落物物品类型和位置两个参数。使用该接口创建的Entity会预置掉落物所需要的相关业务Module，可以直接Spawn到世界中。

\3)    ProjectileEntityService提供了针对抛射物的创建与管理接口，必须提供抛射物ID、位置和速度三个参数。抛射物ID可以是字符名称、绑定的物品名称或者数字ID。使用该接口创建的Entity会预置抛射物所需要的相关业务的Module。该Service还提供了一个接口为任意类型的Entity绑定抛射物所需要的Module，从而让其有抛射物的特性。

\4)    MobEntityService提供了怪物的创建与管理接口，必须提供怪物ID和生成位置两个参数。使用该接口创建的Entity会预置我的世界玩法中怪物所需要的所有Module，包括：装备、死亡经验、攻击力等。

\5)    TileEntityService提供了方块生物的创建与管理接口，必须提供类型和位置两个参数，类型可以是字符名称、绑定的方块类型或方块生物配置。

\6)    NpcService、VirtualEntityService等针对特殊业务的创建接口，目前已经逐步弃用，改成使用模板创建的方式。

## 9.3 模板类型接口

为了更充分的发挥ECS模型的灵活性，Particle服务端提供了一套模板生物系统，该系统允许第三方业务自由组装或创建生物，其模块结构如图9.2所示。

 

图9.2 模板类型接口机构

IEntityTemplateCreator是生物的接口模板，各个业务可以根据需求实现该模板方法，并在EntityTemplateService中注册模板。之后便可以使用注册的Key通过EntityTemplateService获取Entity。

EntityTemplateService成功的将Entity实现与创建流程解耦，允许Entity的创建过程不用再关心其具体实现，极大的提升了代码的灵活性。目前已支持的Entity模板如表9.1所示：

表9.1 Entity模板列表

| 名称                    | 用途                                                 |
| ----------------------- | ---------------------------------------------------- |
| HolographTemplate       | 创建浮空字Entity                                     |
| MobEntityTemplate       | 创建怪物Entity(不提供伤害、掉落等模块，需要自己绑定) |
| VirtualBlockInteractive | 创建虚拟交互生物，用于需要检测玩家点击的场景         |

## 9.4 生物的Spawn与Despawn

Particle服务端中创建的生物并不会自动刷新到世界中，需要业务逻辑手动调用EntitySpawnService的spawn方法。Spawn方法的业务如图9.3所示。

\1)    为Entity绑定Level；

\2)    查找Entity待Spawn的区块；

\3)    回调Entity的区块的绑定逻辑，并标记Entity所Spawn的区块；

\4)    绑定AOI相关模块；

 

图9.3 生物的Spawn过程

## 9.5 生物的配置

### 9.5.1 怪物的配置

Particle服务端针对原版我的世界中的怪物做了一套基础实现，并提供配置文件自定义生物的属性。可配置属性如表9.2所示：

表9.2 怪物的可配置属性

| 名称           | 用途                               |
| -------------- | ---------------------------------- |
| entity         | 生物的ID                           |
| health         | 生命值                             |
| armor          | 护甲                               |
| damage         | 伤害                               |
| bindBoxX       | 碰撞箱中心相对坐标                 |
| bindBoxY       |                                    |
| bindBoxZ       |                                    |
| bindBoxLengthX | 碰撞箱大小                         |
| bindBoxLengthY |                                    |
| bindBoxLengthZ |                                    |
| eyeHeight      | 眼睛高度（关系远程武器的射击位置） |
| speed          | 速度                               |
| maxSpeed       | 最大速度                           |
| experience     | 击杀经验                           |
| gravity        | 重力                               |
| equipment      | 装备                               |
| drops          | 死亡掉落                           |

该配置文件名称为MobEntityConfig.csv，放在config/entity/目录下。在服务端启动后由MobEntityConfigService读取并加载。

### 9.5.2 抛射物的配置

Particle服务端中针对原版我的世界中的抛射物同样做了一套基础实现，并提供配置文件自定义抛射物的属性。可配置属性如表9.3所示：

表9.3 抛射物的可配置属性

| 名称                | 用途                                     |
| ------------------- | ---------------------------------------- |
| id                  | 抛射物的ID                               |
| entityTemplate      | 抛射物所使用的Entity模板ID               |
| damage              | 抛射物基础伤害                           |
| additionDamage      | 抛射物额外伤害（与速度相关）             |
| additionDamageSpeed | 抛射物额外伤害所需速度                   |
| gravity             | 抛射物所受到的重力                       |
| bindBoxX            | 碰撞箱中心相对坐标                       |
| bindBoxY            |                                          |
| bindBoxZ            |                                          |
| autoDirection       | 是否允许抛射物自动纠正朝向（朝速度方向） |
| explosion           | 命中后是否发生爆炸                       |
| explosionPower      | 爆炸威力                                 |

与怪物不同，抛射物的模型通过EntityTemplate创建，这允许玩法逻辑发射任何效果的抛射物，有效提高玩法逻辑的灵活性。除此之外，抛射物还额外增加了autoDirection的配置，打开该配置后服务端会根据抛射物的速度自动纠正抛射物朝向。最后，抛射物默认使用点碰撞箱，因此不用配置碰撞箱大小。

抛射物的伤害与其发射生物无关，伤害由两部分组成：基础伤害和额外伤害。基础伤害是固定值，额外伤害与抛射物的速度成正比，最大为additionDamage，在抛射物速度达到additionDamageSpeed时额外伤害达到最大值。

## 9.6 生物的同步机制

虽然Particle服务端通过ECS模型为生物逻辑提供了非常高的灵活性，但是在与客户端同步生物信息时不同生物的数据包需要做区分。

 

图9.4 通用发包构造器

针对这种情况，Particle提供了一套通用的数据包构造器以屏蔽底层的发包实现。其结构如图9.4所示。

通用发包构造器针对添加、移除和移动操作制定了一套通用的数据包构造结构，服务端玩法引擎层针对不同类型的生物分别提供数据包构造器的实现。之后业务逻辑在创建生物的过程中，根据生物类型的不同绑定其对应的数据包构造器即可。

## 9.7 其它业务Module

Particle服务端生物相关的系统非常多，这里列举部分关键系统。

### 9.7.1 移动系统

移动系统负责记录生物的运动状态等信息，需要注意的是TransformModule是一个通用的位置系统，并不属于移动系统。移动系统的Module包括：

\1)    EntityMovementModule，负责记录生物的当前速度、最大速度等信息；

\2)    AutoDirectionModule，负责根据生物的速度自动纠正生物朝向（抛射物自动朝向功能用的就是该模块）。

### 9.7.2 属性系统

生物属性系统负责生物各种属性、状态的记录，包括：

\1)    EntityHealthModule，负责记录生物的生命值及恢复情况；

\2)    EntityNameModule、DynamicDisplayNameModule，负责生物名称显示相关的逻辑；

\3)    EntityExperienceModule，负责生物等级经验相关的逻辑；

\4)    DeathExperienceModule，负责记录生物被击杀的经验奖励；

\5)    EntityMetaDataModule，负责生物Meta属性的逻辑；

\6)    EntitySatisfactionModule，负责生物饥饿度相关的逻辑；

### 9.7.3 状态系统

负责生物状态相关的记录与处理逻辑，核心为EntityStateModule，可处理的效果包括药水效果、自定义状态效果。

### 9.7.4 骑乘系统

负责生物骑乘关系及相关处理逻辑，包括：

\1)    EntityPassengerModule，标记Entity为乘客，允许输入移动指令；

\2)    EntityVehicleModule，标记Entity为载具，允许同时承载多个Entity；

\3)    MountModule，标记Entity为宠物载具，记录自己的主人；

骑乘系统的乘客与载具并不互斥，一个Entity可以同时为乘客或载具。



 

# 第十章 方块相关系统设计

## 10.1 方块定义与结构

### 10.1.1 方块原型

在Particle服务端中使用方块原型（BlockPrototytpe）管理服务端内的方块定义逻辑，使用枚举类型实现。相比nukkit或spigot使用int类型的方式，使用方块原型在开发过程中更加直观。

方块原型定义了一些成员变量记录属性数据，具体内容如表10.1所示：

表10.1 方块原型成员变量属性列表

| 名称           | 用途                               |
| -------------- | ---------------------------------- |
| id             | 方块的数字ID，与原版的数字ID相对应 |
| name           | 方块的字符串名称，与原版名称相对应 |
| blockElement   | 构成方块的元素成分                 |
| blockGeometry  | 方块的骨架结构                     |
| bindGameObject | 方块原型的ECS数据容器              |
| startRuntimeId | 方块的起始RuntimeId                |
| maxMetadata    | 方块最大metadata                   |

方块原型允许其它业务通过ECS模型为原型添加新的属性，服务端内已使用的ECS属性表10.2所示：

表10.2 方块原型的ECS属性列表

| 名称                    | 用途                             |
| ----------------------- | -------------------------------- |
| BlockCoverModule        | 记录方块是否可被覆盖             |
| BlockScourModule        | 记录方块是否可以被流水冲走       |
| BlockLuminanceModule    | 记录方块亮度信息                 |
| BlockFlammableModule    | 记录方块是否可燃                 |
| BlockHardnessModule     | 记录方块硬度、爆炸阻力和破坏时间 |
| BlockTransparencyModule | 记录方块透明度信息               |

### 10.1.2 方块对象

在方块操作过程中需要使用方块对象实例，该实例的属性如表10.3所示：

表10.3 方块对象属性列表

| 名称 | 用途                       |
| ---- | -------------------------- |
| type | 该方块对象所绑定的方块原型 |
| meta | 该方块对象的子ID           |

如果方块还有其它信息（如植物生长状态），那么该信息会记录在方块对应的TileEntity上。

## 10.2 方块在内存中的结构

Chunk负责存储世界中的方块信息。每个Chunk分别持有一个长度为8的ChunkSection数组，每个ChunkSection存储16*16*16的方块数据。

ChunkSection的属性如表10.4所示：

表10.4 ChunkSection列表

| 名称        | 类型    | 用途                                             |
| ----------- | ------- | ------------------------------------------------ |
| y           | byte    | 该ChunkSection的高度                             |
| blocks      | short[] | 记录区块中方块的数字ID                           |
| data        | byte[]  | 记录区块中方块的子ID                             |
| skyLight    | byte[]  | 该方块位置的天空光照亮度                         |
| blockLight  | byte[]  | 该方块位置的环境（火把、萤石等发光方块）光照亮度 |
| encodeCache | byte[]  | 该ChunkSection发送给客户端的编码缓存             |

## 10.3 方块的存储结构

Particle服务端支持使用mca文件存档格式和自定义Mongodb存档格式存储区块数据。

\1)    mca文件存档格式与原版MC的mca存档格式相兼容，但是如果用Java版的地图需要使用工具转换方块的BlockId，否则存在部分方块id不对应的问题。Particle服务端的ChunkData2RegionFormat类实现了mca存档格式序列化与反序列化操作。

\2)    自定义Mongodb存档格式支持将区块存储到Mongodb操作，Particle服务端的ChunkData2Document和ChunkBlockData2Document类实现了Mongodb Document格式的序列化与反序列化操作，其中后者仅存储方块数据。

## 10.4 方块的网络同步结构

在玩家登陆后需要服务端下发游戏场景中的区块数据给玩家，Particle服务端支持V1和V2版本的发送格式：

\1)    V1版本格式所有版本的客户端均支持，该格式下方块使用byte类型存储，按照xzy的顺序填充区块数据。这种格式仅支持同步ID小于256的方块。

\2)    V2版本格式仅支持海洋版本之后的客户端(>=1.5)，该格式下发送数据前会先按ChunkSection分组编码，分别统计每个ChunkSection的方块种类，为每种方块分配一个临时ID并记录方块名称与临时ID的关系，最后使用SignedVarInt类型存储所有方块的临时ID，按照xzy的顺序填充区块数据。这种格式支持同步ID大于256的方块，是Particle服务端默认使用的同步格式。

## 10.5 方块的业务逻辑

### 10.5.1 方块交互处理

Particle服务端使用ECS模型处理方块的交互处理。在服务端启动后，BlockInteractiveService为需要交互的方块原型绑定BlockInteractedModule，并记录该方块的交互回调处理器。

 

图10.1 方块交互处理流程

当玩家与方块交互时，服务端会调用BlockInteractiveService方法处理交互逻辑，其流程如图10.1所示。

\1)    服务端构造并发送交互事件，如果事件被取消则停止后续流程的处理；

\2)    获取BlockPrototype所绑定的BlockInteractedModule;

\3)    如果BlockInteractedModule配置了回调处理器，则执行回调逻辑；

\4)    如果BlockInteractedModule标记有对应的TileEntity，则获取TileEntity并执行玩家与TileEntity的交互处理操作。

### 10.5.2 方块操作处理

BlockWorldService记录了方块操作相关的处理器，在服务端启动后初始化所有回调操作。具体业务包括：

\1)    onBlockPrePlaced，方块放置逻辑执行前执行该处理器逻辑，主要用于一些特殊方块放置前的合法性检查；

\2)    handleBlockPlaced（鹏鹏添加），方块允许放置后执行该处理器逻辑（方块放置事件没有被取消且放置位置合法），主要用于执行方块的放置操作；

\3)    onBlockPlaced，方块放置逻辑执行结束最后执行该处理逻辑，用于执行一些特殊方块放置后的业务操作；

\4)    onBlockPreDestroy，方块破坏逻辑执行前执行该处理器逻辑，主要用于计算方块破坏前的准备操作，如掉落物计算；

\5)    onBlockDestroyed，方块破坏完成后执行该处理器逻辑，用于处理一些特殊方块破坏后的业务操作（如清理TileEntity）；

\6)    updateAround，方块更新处理器逻辑，当方块被放置或破坏时会对其周围8个方向的方块执行更新操作。

 

 



 

# 第十一章 物品相关系统设计

## 11.1 物品定义与结构

### 11.1.1 物品原型

在Particle服务端中使用物品原型（ItemPrototytpe）管理服务端内的物品定义逻辑。

物品原型定义了一些成员变量记录属性数据，具体内容如表9.1所示：

表11.1 物品原型成员变量属性列表

| 名称           | 用途                                               |
| -------------- | -------------------------------------------------- |
| id             | 物品的数字ID，与原版的数字ID相对应                 |
| name           | 物品的字符串名称，与原版名称相对应                 |
| runtimeID      | 物品的运行时ID，为以后客户端升级做准备，暂时未启用 |
| maxMetadata    | 方块最大metadata                                   |
| maxStackSize   | 物品最大堆叠数量                                   |
| itemTags       | 物品Tag列表，用于表示物品的属性                    |
| bindGameObject | 物品原型的ECS数据容器                              |

与方块原型类似，物品原型允许其它业务通过ECS模型为原型添加新的属性，服务端内已使用的ECS属性表11.2所示：

表11.2 方块原型成员变量属性列表

| 名称                              | 用途                                           |
| --------------------------------- | ---------------------------------------------- |
| ItemElementAttributeModule        | 物品元素属性模块，用于魔法玩法记录物品属性数据 |
| ItemDefaultElementAttributeModule | 物品默认属性模块，用于魔法玩法记录物品属性数据 |

### 11.1.2 物品对象

在物品操作过程中需要使用物品对象实例，该实例的属性如表9.3所示：

表11.3 物品对象属性列表

| 名称           | 用途                       |
| -------------- | -------------------------- |
| itemType       | 该物品对象所绑定的物品原型 |
| count          | 物品堆叠数量               |
| meta           | 该方块对象的子ID           |
| enchantments   | 物品的附魔列表             |
| lore           | 物品的Lore数据             |
| itemBindStates | 物品所绑定的状态数据       |
| nbt            | 物品所绑定的NBT数据        |

物品的很多额外数据通过NBT管理，在序列化过程中从NBT提取数据设置对应状态。

## 11.2 物品的NBT

NBT是我的世界客户端区分不同物品的条件之一，服务端在与客户端同步物品数据的过程中会将物品的属性序列化至NBT中，避免客户端误将不同属性的物品合并产生异常。在物品持久化过程中，Particle服务端同样会使用NBT作为持久化数据结构。

## 11.3 物品Lore的使用

物品Lore用于给物品添加额外的描述信息，Particle服务端对Lore的逻辑进行了更进一步的封装，作为一套物品信息展示入口。该机制将Lore的展示与逻辑分离，在逻辑层面提供接口设置物品的Lore数据，在展示层面根据物品的属性、Lore数据生成NBT中用于展示的Lore数据，让物品属性的表示更加方便。
