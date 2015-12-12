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
一个TCP会话
每个session对应1个id, 这个id仅相对于Peer,并非全局id, id使用自增算法生成, 服务器进程重启前不重复(64位)

使用Send函数直接发送协议消息,RawSend发送裸封包

接收消息时, 通过在EventQueue上注册回调达成, 而1个Peer对应1个EventQueue