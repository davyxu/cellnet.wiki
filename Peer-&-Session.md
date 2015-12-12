cellnet对TCP长连接有一套特有的管理方法:Peer & Session

# Peer
connector和acceptor的统称
它们总是通过1个address开启连接/侦听

## connector
connector代表连接器, 总是连接到acceptor,一对一
连上后, 产生1个Session

## acceptor
acceptor代表接受器, 总是接受多个connector的连接, 一对多
每接受1个连接, 生成1个Session, 管理多个连接, 可进行广播

# Session
一个TCP会话, 可进行发送消息
接收消息时, 通过在EventQueue上注册回调达成, 而1个Peer对应1个EventQueue