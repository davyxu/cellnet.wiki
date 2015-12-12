在cellnet中, 通过EventQueue和EventPipe来协调线程, 消息, 逻辑之间的关系

定位
===
EventPipe的作用宛如其名,可以理解为Windows消息泵
EventQueue队列投递后, 需要EventPipe决定如何进行消息/事件的驱动

关系
====
EventQueue需要从EventPipe分配(EventQueue.AddQueue), 因为EventPipe需要进行队列管理. 
AddQueue无需从外部调用, 由Peer内部自动调用完成

线程处理
====
这里我们将1个EventPipe放置在1个goroutine里
由于cellnet鼓励单线程处理逻辑, 因此全局我们一般只会有1个EventPipe, 也就是1个goroutine来处理事件和消息

这样的处理对于游戏服务器来说并不慢, 因为socket层是多个goroutine组成的, 工作在多核下

