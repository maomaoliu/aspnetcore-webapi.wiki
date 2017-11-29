### 任务描述：

创建一个webapi的项目

```
$ mkdir booking-api
$ cd booking-api
$ dotnet new sln -n BookingApi
$ dotnet new webapi -n BookingApi
$ dotnet sln add ./BookingApi/BookingApi.csproj
```

使用IDE打开solution，查看代码结构。

### 参考：

查看可用的`dotnet`命令

`$ dotnet -h`

查看可以创建的项目类型

`$ dotnet new -h`
