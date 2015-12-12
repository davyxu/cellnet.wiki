* 学习cellnet需要什么基础?
> 熟悉Golang, 新手1个月, 老司机1周左右.熟悉Protobuf的原理及基本使用

* cellnet和asio的C++服务器以及Java服务器比有什么优势, 我为什么要选用cellnet?
> Golang上手简单, 1周左右即可贡献代码. 其他语言没法和它比. 基于Golang的cellnet在不断壮大中既然和Golang一样保持简单的用法
还有什么比简单更能吸引你?

* cellnet能用于http连接和非游戏领域么?
> cellnet定位是基于TCP长连接的游戏服务器, Golang本身已经对http短连接支持很好. 对于非游戏领域中,对逻辑处理简单, 开发便利性有要求时, 可以考虑cellnet

* cellnet在TCP上进行数据交换的协议采用哪种? 能自定义或者用第三方的协议么?
> cellnet默认使用protobuf进行数据交换, 初期设计原则是整合方式的. 架构上对第三方协议进行了一些接口保留. 后期会考虑第三方协议支持

* cellnet怎么快速开始编写一套服务器逻辑?
> https://github.com/davyxu/cellnet 默认只提供了基础连接, 配置, 协议的管理.用这些库写一些简单的逻辑是完全够了.
很快cellnet将推出游戏服务器框架, 支持各种游戏服务器中各种复杂情况处理, 甚至类似于网易的pomelo一样, 提供一部分的逻辑供参考
让你的逻辑编写更快, 尽请期待

* cellnet支持udp么?
> 不支持

* 我能将cellnet调成多线程同步处理逻辑来进一步提高效率么?
> 这不是cellnet主张的, 题主慎重

* cellnet现在只支持mangodb, 会有MySQL支持么?
> 会的, 很快将提供MySQL的自动语句生成的访问器
