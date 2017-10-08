1. In Visual Studio, create a .Net Core class library project called TestDbContext.
2. Add a reference to [Mendz.Data](https://www.nuget.org/packages/Mendz.Data).
3. Add a reference to [Mendz.Data.EntityFramework](https://www.nuget.org/packages/Mendz.Data.EntityFramework).
4. Add a reference to [Microsoft.EntityFrameworkCore](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore/).
5. Add a reference to [Microsoft.EntityFrameworkCore.SqlServer](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.SqlServer/).
6. Add a reference to [TestModels](https://github.com/etmendz/Mendz/wiki/Sample:-TestModels).
7. Add a class file named TestContext.cs, and enter the following:
```C#
using Mendz.Data;
using Mendz.Data.EntityFramework;
using Microsoft.EntityFrameworkCore;
using TestModels;

namespace TestDbContext
{
    public class TestContext : DbContext
    {
        public DbSet<Test> Test { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseSqlServer(DataSettingOptions.ConnectionStrings[EntityFrameworkDataSettingOption.Name]);
        }
    }
}
```
In order for this to work in an application, appsettings.json must contain an entry/section for DataSettings.
```C#
{
    "DataSettings": {
        "ConnectionStrings": {
            "EntityFrameworkConnectionString" : "connection string for TestContext"
        }
    }
}
```
In the application startup or initialization routine, the DataSettings should be loaded into DataSettingOptions as follows:
```C#
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
            DataSettingOptions.Initialize(Configuration.GetSection("DataSettings").Get<DataSettings>());
        }
```