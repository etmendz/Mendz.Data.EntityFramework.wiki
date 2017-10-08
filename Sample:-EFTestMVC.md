1. In Visual Studio, create a new ASP.Net MVC web project called EFTestMVC.
2. Add a reference to [Mendz.Data](https://www.nuget.org/packages/Mendz.Data).
3. Add a reference to [TestDbContext](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/Sample:-TestDbContext).
4. Add a reference to [TestModels](https://github.com/etmendz/Mendz/wiki/Sample:-TestModels).
5. In appsettings.json, add the following entry (assuming you have a (LocalDB)\\MSSQLLocalDB\TestDB instance):
```JSON
  "DataSettings": {
    "ConnectionStrings": {
      "EntityFrameworkConnectionString": "Data Source=(LocalDB)\\MSSQLLocalDB;Database=TestDbContext.TestContext;Initial Catalog=TestDB;Integrated Security=True;Pooling=False"
    }
  }
```
6. In Startup.cs, update Startup() constructor as follows:
```C#
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
            DataSettingOptions.Initialize(Configuration.GetSection("DataSettings").Get<DataSettings>());
        }
```