
开发环境
====
推荐使用LiteIDE进行开发及查看
https://github.com/visualfc/liteide

依赖库安装
====
go get github.com/golang/protobuf/proto

go get github.com/BurntSushi/toml

go get gopkg.in/mgo.v2

测试运行
====
准备好的你的GOPATH

git get https://github.com/davyxu/cellnet

在cellnet目录下
go test ./... github.com/davyxu/cellnet/test
