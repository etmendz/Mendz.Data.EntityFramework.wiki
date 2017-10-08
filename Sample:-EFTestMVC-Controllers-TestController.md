1. In EFTestMVC's Controllers folder, add a class file named TestController.cs and enter the following:
```C#
using EFTestRepositories;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using TestModels;

namespace EFTestMVC.Controllers
{
    public class TestController : Controller
    {
        private TestRepository TestRepository { get; set; }

        public override void OnActionExecuting(ActionExecutingContext context)
        {
            TestRepository = new TestRepository();
            base.OnActionExecuting(context);
        }

        public override void OnActionExecuted(ActionExecutedContext context)
        {
            TestRepository.Dispose();
            base.OnActionExecuted(context);
        }

        // GET: Test
        public ActionResult Index()
        {
            return View(TestRepository.Search<object, object>(null, null));
        }

        // GET: Test/Details/5
        public ActionResult Details(int id)
        {
            return View(TestRepository.Read(new Test() { TestID = id }));
        }

        // GET: Test/Create
        public ActionResult Create()
        {
            return View();
        }

        // POST: Test/Create
        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult Create([Bind("Code,Name,Description")] Test test)
        {
            try
            {
                if (ModelState.IsValid)
                {
                    TestRepository.Create(test);
                }
                return RedirectToAction(nameof(Index));
            }
            catch
            {
                return View();
            }
        }

        // GET: Test/Edit/5
        public ActionResult Edit(int id)
        {
            return View(TestRepository.Read(new Test() { TestID = id }));
        }

        // POST: Test/Edit/5
        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult Edit([Bind("TestID,Code,Name,Description")] Test test)
        {
            try
            {
                if (ModelState.IsValid)
                {
                    Test.ModifiedBy = "User";
                    Test.ModifiedDate = DateTime.Now;
                    TestRepository.Update(test);
                }
                return RedirectToAction(nameof(Index));
            }
            catch
            {
                return View();
            }
        }

        // GET: Test/Delete/5
        public ActionResult Delete(int id)
        {
            return View(TestRepository.Read(new Test() { TestID = id }));
        }

        // POST: Test/Delete/5
        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult Delete(int id, IFormCollection formCollection)
        {
            try
            {
                TestRepository.Delete(new Test() { TestID = id });
                return RedirectToAction(nameof(Index));
            }
            catch
            {
                return View();
            }
        }
    }
}
```