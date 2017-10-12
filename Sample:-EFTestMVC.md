# ***Obsolete***
*See [Mendz.Data Wiki](https://github.com/etmendz/Mendz.Data/wiki) for recommendation and samples.*
1. In Visual Studio, create a new ASP.Net Core MVC web project called EFTestMVC.
2. Add a reference to [Mendz.Data](https://www.nuget.org/packages/Mendz.Data).
3. Add a reference to [EFTestRepositories](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/Sample:-EFTestRepositories).
4. Add a reference to [TestModels](https://github.com/etmendz/Mendz/wiki/Sample:-TestModels).
5. In appsettings.json, add the following entry:
```JSON
  "DataSettings": {
    "ConnectionStrings": {
      "EntityFrameworkConnectionString": "Data Source=(LocalDB)\\MSSQLLocalDB;Database=TestDbContext.TestContext;Initial Catalog=TestDB;Integrated Security=True;Pooling=False"
    }
  }
```
6. In Startup.cs, add "using Mendz.Data;" and update Startup() constructor as follows:
```C#
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
            DataSettingOptions.Initialize(Configuration.GetSection("DataSettings").Get<DataSettings>());
        }
```
7. Add the [TestController](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/Sample:-EFTestMVC-Controllers-TestController).
8. In the Views folder, add a sub-folder named Test. In the Views/Test folder:
* Add [Index](https://github.com/etmendz/Mendz/wiki/Sample:-MVC-Views-Test-Index)
* Add [Create](https://github.com/etmendz/Mendz/wiki/Sample:-MVC-Views-Test-Create)
* Add [Details](https://github.com/etmendz/Mendz/wiki/Sample:-MVC-Views-Test-Details)
* Add [Edit](https://github.com/etmendz/Mendz/wiki/Sample:-MVC-Views-Test-Edit)
* Add [Delete](https://github.com/etmendz/Mendz/wiki/Sample:-MVC-Views-Test-Delete).
9. Setup [TestDB](https://github.com/etmendz/Mendz/wiki/Sample:-TestDB).
10. Build and run EFTestMVC (Debug). In the launched browser's address bar, append "/Test" (without quotes) to the URL and press enter.

Have fun!