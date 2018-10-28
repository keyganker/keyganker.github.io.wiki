laravel处理请求流程，包含两个部分：初始化框架 和 处理请求
## 初始化流程：
一、加载autoload

二、加载bootstrap/app.php，初始化Application对象：

	1、调用Application初始化方法：
		1.1、注册baseBinding
		1.2、注册基本的service provider：EventServiceProvider和RoutingServiceProvider
		1.3、注册核心的ContainerAlias

	2、绑定三个接口和实现类的关系，并且是单例模式（两个kernel：console和http，一个exception handler）
	
	3、根据环境（cli、cgi）不同，选一个上一步中绑定的kernel初始化

三、调用上一步中初始化好的kernel的handle方法，开始初始化各个服务组件  

	1、调用Application的instance()方法将request对象注册为全局唯一，清理已处理的请求

	2、调用kenel自身bootstrap()方法开始启动框架

		2.1、调用Application的bootstrapWith()方法加载核心引导程序，并调用相应引导程序的bootstrap()方法启动，执行各个引导程序对应的加载工作；这其中的引导程序包括：  
			2.1.1、DetectEnvironment-探测环境（开发、测试）  
			2.1.2、LoadConfiguration-加载conf目录下所有配置  
			2.1.3、ConfigureLogging-日志  
			2.1.4、HandleExceptions-异常处理  
			2.1.5、RegisterFacades-facades注册器  
			2.1.6、RegisterProviders-Provider注册器,执行各个ServieProvider的register方法  
			2.1.7、BootProviders-程序启动器  
		2.2、在上一步中，依次调用了引导程序的bootstrap方法，而最后一个BootProviders的bootstrap()方法则调用了Application的的boot方法启动程序；启动的操作就是：
			2.2.1、触发bootingCallbacks回调函数
			2.2.2、加载2.1.6中在RegisterProviders的bootstrap()方法load的所有ServiceProviders（最终是通过Application的bootProvider方法调用各个ServiceProvider的boot方法）
			2.2.3、设置booted标记位，再次触发bootedCallbacks回调函数

	3、开始创建Pipline处理请求