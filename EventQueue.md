在cellnet中, 通过EventQueue和EventPipe来协调线程, 消息, 逻辑之间的关系


EventQueue就是消息/事件队列, 队列总是出现在生产者和消费者之间, 这里的生产者可以是socket, 可以是一个timer的goroutine死循环不断产生定时事件

生产者端
====
生产者通过PostData将消息, 数据, 事件投递到队列, 队列就是Golang的Buffered Channel 

消费者, 就是逻辑处理端, 表现出来就是一系列的函数回调, 通过id来与投递到事件队列中的数据进行定位.id理解为msgid其实就是协议号, 理解为eventid其实就是响应的事件类型. 

之所以这里要用id而不是name, 为的是传输数据最小化.这对于web开发来说不是友好的, 但对于流量敏感的手机游戏服务器来说无疑是最好的

cellnet在util包里提供了将name映射为id的方法StringHashNoCase, 其实用crc算法将字符串转为32位整形.

消费者端
===
消费者中事件回调的注册是一个枯燥的过程, 意味着大量重复容易敲错的代码, 因此socket包提供了一些封装的方法来解决问题:
```go
func RegisterSessionMessage(eq cellnet.EventQueue, msgIns interface{}, userHandler func(interface{}, cellnet.Session)) *cellnet.MessageMeta {

	msgMeta := cellnet.NewMessageMeta(msgIns)

	eq.RegisterCallback(msgMeta.ID, func(data interface{}) {

		if ev, ok := data.(*SessionEvent); ok {

			rawMsg, err := cellnet.ParsePacket(ev.Packet, msgMeta.Type)

			if err != nil {
				log.Errorln("[cellnet] unmarshaling error:\n", err)
				return
			}

			log.Debugf("#recv(%s) sid: %d %s(%d)|%s", ev.Ses.FromPeer().Name(), ev.Ses.ID(), msgMeta.Name, len(ev.Packet.Data), rawMsg.(proto.Message).String())

			userHandler(rawMsg, ev.Ses)

		}

	})

	return msgMeta
}

```

因为Golang现阶段(1.5.2)不支持模板, 因此只能将消息类型构建实例(msgIns)传入本函数, 然后通过反射知晓这个消息类型实例的类型名, 进而转成id, 与生产者投递过来的事件进行一一挂接

