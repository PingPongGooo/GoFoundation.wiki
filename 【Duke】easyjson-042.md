### 更快的JSON 解析

EasyJSON 采用代码生成而非反射

安装

go get -u github.com/mailru/easyjson/...

使用
easyjson -all  <结构定义>.go
```
D:\Develop\GoWork\bin\easyjson.exe -all struct_def.go
```


```
go test -bench=.
```