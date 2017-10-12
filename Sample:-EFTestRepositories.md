# ***Obsolete***
*See [Mendz.Data Wiki](https://github.com/etmendz/Mendz.Data/wiki) for recommendation and samples.*
1. In Visual Studio, create a .Net Core class library project called EFTestRepositories.
2. Add a reference to [Mendz.Data](https://www.nuget.org/packages/Mendz.Data).
3. Add a reference to [Mendz.Data.EntityFramework](https://www.nuget.org/packages/Mendz.Data.EntityFramework).
4. Add a reference to [TestDbContext](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/Sample:-TestDbContext).
5. Add a reference to [TestModels](https://github.com/etmendz/Mendz/wiki/Sample:-TestModels).
6. Add a class file named TestRepository.cs, and enter the following:
```C#
using Mendz.Data;
using Mendz.Data.EntityFramework;
using Mendz.Data.Repository;
using System;
using System.Collections.Generic;
using System.Linq;
using TestDbContext;
using TestModels;

namespace EFTestRepositories
{
    public class TestRepository : EntityFrameworkDbRepositoryBase<TestContext>, 
        IDbDataCreatable<Test>, IDbDataReadable<Test>, IDbDataUpdatable<Test>, IDbDataDeletable<Test>,
        IDbDataSearchable<Test>
    {
        public TestRepository()
            : base()
        {
        }

        internal TestRepository(TestContext dbDataContext)
            : base(dbDataContext)
        {
            DbDataContext = dbDataContext;
        }

        public Test Create(Test model, dynamic expansion = null, List<ResultInfo> result = null)
        {
            DbDataContext.Add(model);
            DbDataContext.SaveChanges();
            return model;
        }

        public Test Read(Test model, dynamic expansion = null, List<ResultInfo> result = null)
        {
            return DbDataContext.Test.SingleOrDefault(m => m.TestID ==  model.TestID);
        }

        public Test Update(Test model, dynamic expansion = null, List<ResultInfo> result = null)
        {
            DbDataContext.Update(model);
            DbDataContext.SaveChanges();
            return model;
        }

        public Test Delete(Test model, dynamic expansion = null, List<ResultInfo> result = null)
        {
            DbDataContext.Remove(model);
            DbDataContext.SaveChanges();
            return model;
        }

        public IEnumerable<Test> Search<F, S>(F filter, S sort, 
            dynamic expansion = null, PagingInfo paging = null, List<ResultInfo> result = null)
        {
            return DbDataContext.Test.ToList();
        }
    }
}
```