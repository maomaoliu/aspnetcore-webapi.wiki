### 任务描述：

使用以下既有代码，实现IBookingService并注入Controller，使API实现对Booking的操作。

- 创建 Model `Booking`：
    
    ```
    public class Booking
    {
        public int Id { get; set; }
        public string Pnr { get; set; }
        public string Status { get; set; }
    }
    ```
- 创建 Store：

	```
	public sealed class BookingStore
	{
	    private IList<Booking> _bookings = new List<Booking> { new Booking() { Id = 0, Pnr = "abcdef", Status = "open" } };
	    private int idIndex = 1;
	
	    private BookingStore()
	    {
	        
	    }
	    
	    private static readonly Lazy<BookingStore> lazy =
	        new Lazy<BookingStore>(() => new BookingStore());
	    
	    public static BookingStore Instance { get { return lazy.Value; } }
	
	
	    public IEnumerable<Booking> GetAll()
	    {
	        return _bookings;
	    }
	
	    public Booking Get(int id)
	    {
	        return _bookings.First(booking => booking.Id == id);
	    }
	
	    public bool Delete(int id)
	    {
	        return _bookings.Remove(Get(id));
	    }
	
	    public void Add(Booking booking)
	    {
	        booking.Id = idIndex;
	        idIndex += 1;
	        _bookings.Add(booking);
	    }
	
	    public void Update(int id, Booking booking)
	    {
	        var oriBooking = Get(id);
	        oriBooking.Pnr = booking.Pnr;
	        oriBooking.Status = booking.Status;
	    }
	}
	```
- 创建Service：

	```
    public interface IBookingService
    {
        IEnumerable<Booking> GetAll();
        void Add(Booking value);
        Booking Get(int id);
        void Update(int id, Booking value);
        void Delete(int id);
    }
	```
	
- 注册Service

	```
	public void ConfigureServices(IServiceCollection services)
	{
	    services.AddMvc();
	    services.AddTransient<IBookingService, BookingService>();
	}
	```

  - By Constructor:

	```
	private IBookingService _bookingService;
	
	public ValuesController(IBookingService bookingService)
	{
	    _bookingService = bookingService;
	}
	```

  - By method:

	```
	public IEnumerable<Booking> Get([FromServices] IBookingService bookingService)
	{
	    return bookingService.GetAll();
	}
	```

### 参考：

- 如果多个控制器操作需要相同的服务，请考虑使用构造函数注入请求这些依赖关系。 
- 如果仅的单个操作方法必须使用该服务，请考虑使用操作注入请求依赖项。

[ASP .Net Core依赖注入](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/dependency-injection)

[Service的生命周期](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection#service-lifetimes-and-registration-options)