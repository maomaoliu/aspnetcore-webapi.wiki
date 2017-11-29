### 任务描述：

#### 完成对`Controller`的`Get()`方法的单元测试。

```
$ cd booking-api
$ dotnet new xunit -n BookingApi.Test
$ cd BookingApi.Test
$ dotnet add reference ../BookingApi/BookingApi.csproj
$ cd ..
$ dotnet sln add BookingApi.Test/BookingApi.Test.csproj
```

创建测试，并修改其方法，完成单元测试。

需要使用的包Moq：

`<PackageReference Include="Moq" Version="4.7.145" />`

```
public class BookingsControllerTests
{
    [Fact]
    public void GetBookings()
    {
        Assert.False(true);
    }
}
```

#### 完成对请求`GET /api/bookings`的集成测试。

```
$ mkdir BookingApi.IntegrationTests
$ cd BookingApi.IntegrationTests
$ dotnet new xunit
$ dotnet add reference ../BookingApi/BookingApi.csproj
$ cd ..
$ dotnet sln add BookingApi.IntegrationTests/BookingApi.IntegrationTests.csproj
```

需要使用的包：

```
<PackageReference Include="Microsoft.AspNetCore.TestHost" Version="2.0.1" />
<PackageReference Include="Newtonsoft.Json" Version="11.0.1-beta1" />
```

```

public class RetrieveBookingsTests
{
    private readonly TestServer _server;
    private readonly HttpClient _client;

    public RetrieveBookingsTests()
    {
        _server = new TestServer(new WebHostBuilder()
            .UseStartup<Startup>());
        _client = _server.CreateClient();
    }

    [Fact]
    // TODO: to test "/api/bookings"
    public void ShouldGetBookingList()
    {
        Assert.False(true);
    }
}
```

### 参考：

[Unit testing C# in .NET Core using dotnet test and xUnit](https://docs.microsoft.com/en-au/dotnet/core/testing/unit-testing-with-dotnet-test)

[Integration testing in ASP.NET Core](https://docs.microsoft.com/en-au/aspnet/core/testing/integration-testing)