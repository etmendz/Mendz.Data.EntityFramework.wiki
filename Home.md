# ***Obsolete***
*See [Mendz.Data Wiki](https://github.com/etmendz/Mendz.Data/wiki) for recommendation and samples.*
# Welcome to the Mendz.Data.EntityFramework wiki!
Mendz.Data.EntityFramework provides Mendz.Data-aware classes and types for creating Entity Framework-compatible contexts and repositories.
## Announcements
Date | Description
---- | -----------
10/12/2017 | **Obsolete**<br />*Mendz.Data.EntityFramework 1.0.0 is now obsolete. Mendz.Data.EntityFramework 1.0.0 is compatible only with Mendz.Data 1.0.0. The recommendation is to use Mendz.Data 1.1.0 or higher to define EF repositories derived from Mendz.Data.Common.DbRepositoryBase. See [Mendz.Data Wiki](https://github.com/etmendz/Mendz.Data/wiki) for recommendation and samples.*
10/7/2017 | Released v1.0.0.
## Contents
Name | Description
---- | -----------
[EntityFrameworkDataSettingOption](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/EntityFrameworkDataSettingOption) | Provides the data setting options for DbContext instance access.
[EntityFrameworkDbRepositoryBase](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/EntityFrameworkDbRepositoryBase) | The base class for Entity Framework-compatible repositories.
## Examples
* [TestDbContext](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/Sample:-TestDbContext) shows how to create a semi-self-initializing DbContext instance.
* [EFTestRepositories](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/Sample:-EFTestRepositories) shows a sample repository that derives from EntityFrameworkDbRepositoryBase and implements the Mendz.Data.Repository CRUDS interfaces.
* [TestController](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/Sample:-EFTestMVC-Controllers-TestController) shows how to use EFTestRepositories in a controller.
* [EFTestMVC](https://github.com/etmendz/Mendz.Data.EntityFramework/wiki/Sample:-EFTestMVC) walks through creating an ASP.Net Core MVC application using Mendz.Data and Mendz.Data.EntityFramework.
## Download
[NuGet package](https://www.nuget.org/packages/Mendz.Data.EntityFramework/)