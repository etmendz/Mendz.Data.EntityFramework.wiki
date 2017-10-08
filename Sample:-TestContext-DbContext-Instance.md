In this sample, the TestDbContext class library must add a reference [Microsoft.EntityFrameworkCore.SqlServer](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.SqlServer/).
```C#
using Mendz.Data;
using Mendz.Data.EntityFramework;
using Microsoft.EntityFrameworkCore;
///using TestModels;

namespace TestDbContext
{
    public class TestContext : DbContext
    {
        //public DbSet<Xxx> Xxx { get; set; }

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