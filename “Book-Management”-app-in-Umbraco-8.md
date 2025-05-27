## 🏗️ Project Structure Overview

```
/App_Plugins/BookManager/
    /dashboard/
        dashboard.html
        dashboard.controller.js
    /services/
        bookService.js
/Controllers/
    BookApiController.cs
/Models/
    Book.cs
/Repositories/
    BookRepository.cs
/Services/
    BookService.cs
/Composers/
    BookManagerComposer.cs
/Migrations/
    CreateBookTableMigration.cs
```

---

## 1️⃣ Create the Book Model (`Book.cs`)

```csharp
namespace YourNamespace.Models
{
    public class Book
    {
        public int Id { get; set; }
        public string Title { get; set; }
        public string Author { get; set; }
        public int Year { get; set; }
        public string ISBN { get; set; }
    }
}
```

---

## 2️⃣ Create the Custom Table Migration (`CreateBookTableMigration.cs`)

You need a table for books—do this with an Umbraco migration.

```csharp
using Umbraco.Core.Migrations;
using Umbraco.Core.Persistence.DatabaseAnnotations;

namespace YourNamespace.Migrations
{
    public class CreateBookTableMigration : MigrationBase
    {
        public CreateBookTableMigration(IMigrationContext context) : base(context) { }

        public override void Migrate()
        {
            if (!TableExists("Books"))
            {
                Create.Table("Books")
                    .WithColumn("Id").AsInt32().PrimaryKey("PK_Books_Id").Identity()
                    .WithColumn("Title").AsString(255)
                    .WithColumn("Author").AsString(255)
                    .WithColumn("Year").AsInt32()
                    .WithColumn("ISBN").AsString(50)
                    .Do();
            }
        }
    }
}
```

---

## 3️⃣ Repository Layer with NPoco (`BookRepository.cs`)

Handles direct DB operations.

```csharp
using NPoco;
using Umbraco.Core.Persistence;
using Umbraco.Core.Scoping;
using YourNamespace.Models;
using System.Collections.Generic;

namespace YourNamespace.Repositories
{
    public class BookRepository
    {
        private readonly IScopeProvider _scopeProvider;

        public BookRepository(IScopeProvider scopeProvider)
        {
            _scopeProvider = scopeProvider;
        }

        public IEnumerable<Book> GetAll()
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                return scope.Database.Fetch<Book>("SELECT * FROM Books");
            }
        }

        public Book GetById(int id)
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                return scope.Database.SingleOrDefault<Book>("SELECT * FROM Books WHERE Id = @0", id);
            }
        }

        public void Insert(Book book)
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                scope.Database.Insert(book);
                scope.Complete();
            }
        }

        public void Update(Book book)
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                scope.Database.Update(book);
                scope.Complete();
            }
        }

        public void Delete(int id)
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                scope.Database.Execute("DELETE FROM Books WHERE Id = @0", id);
                scope.Complete();
            }
        }
    }
}
```

---

## 4️⃣ Service Layer (`BookService.cs`)

Business logic goes here. Uses dependency injection to access the repo.

```csharp
using System.Collections.Generic;
using YourNamespace.Models;
using YourNamespace.Repositories;

namespace YourNamespace.Services
{
    public class BookService
    {
        private readonly BookRepository _repo;

        public BookService(BookRepository repo)
        {
            _repo = repo;
        }

        public IEnumerable<Book> GetAll() => _repo.GetAll();
        public Book GetById(int id) => _repo.GetById(id);
        public void Add(Book book) => _repo.Insert(book);
        public void Update(Book book) => _repo.Update(book);
        public void Delete(int id) => _repo.Delete(id);
    }
}
```

---

## 5️⃣ API Controller (`BookApiController.cs`)

Exposes REST endpoints for your dashboard.

```csharp
using System.Collections.Generic;
using System.Web.Http;
using Umbraco.Web.WebApi;
using YourNamespace.Models;
using YourNamespace.Services;

namespace YourNamespace.Controllers
{
    public class BookApiController : UmbracoAuthorizedApiController
    {
        private readonly BookService _service;

        public BookApiController(BookService service)
        {
            _service = service;
        }

        [HttpGet]
        public IEnumerable<Book> GetAll() => _service.GetAll();

        [HttpGet]
        public Book GetById(int id) => _service.GetById(id);

        [HttpPost]
        public void PostSave(Book book)
        {
            if (book.Id == 0)
                _service.Add(book);
            else
                _service.Update(book);
        }

        [HttpPost]
        public void PostDelete(int id)
        {
            _service.Delete(id);
        }
    }
}
```

---

## 6️⃣ Register Everything with a Composer (`BookManagerComposer.cs`)

Makes sure services are registered for DI and the migration runs.

```csharp
using Umbraco.Core;
using Umbraco.Core.Composing;
using Umbraco.Core.Migrations;
using Umbraco.Core.Scoping;
using HighlyDeveloped.Core.Repositories;
using HighlyDeveloped.Core.Services;
using HighlyDeveloped.Core.Migrations;
using Umbraco.Core.Migrations.Upgrade;
using Umbraco.Core.Services;
using Umbraco.Core.Logging;

namespace YourNamespace.Composers
{
    public class BookManagerComposer : IUserComposer
    {
        public void Compose(Composition composition)
        {
            composition.Register<BookRepository>(Lifetime.Singleton);
            composition.Register<BookService>(Lifetime.Singleton);
            composition.Components().Append<BookMigrationComponent>();
        }
    }

    public class BookMigrationComponent : IComponent
    {
        private readonly IScopeProvider _scopeProvider;
        private readonly IMigrationBuilder _migrationBuilder;
        private readonly IKeyValueService _keyValueService;
        private readonly ILogger _logger;

        // Add IKeyValueService and ILogger to the constructor
        public BookMigrationComponent(
            IScopeProvider scopeProvider,
            IMigrationBuilder migrationBuilder,
            IKeyValueService keyValueService,
            ILogger logger)
        {
            _scopeProvider = scopeProvider;
            _migrationBuilder = migrationBuilder;
            _keyValueService = keyValueService;
            _logger = logger;
        }

        public void Initialize()
        {
            var migrationPlan = new MigrationPlan("BookTable");
            migrationPlan.From(string.Empty).To<CreateBookTableMigration>("create-book-table");
            var upgrader = new Upgrader(migrationPlan);

            // Pass ALL required dependencies in the right order
            upgrader.Execute(_scopeProvider, _migrationBuilder, _keyValueService, _logger);
        }

        public void Terminate() { }
    }
}
```

---

## 7️⃣ Custom Dashboard UI (AngularJS in `/App_Plugins/BookManager/`)

### `package.manifest`

```json
{
  "dashboards": [
    {
      "alias": "bookManagerDashboard",
      "view": "/App_Plugins/BookManager/dashboard/dashboard.html",
      "sections": ["content"],
      "weight": 10,
      "label": "Book Manager"
    }
  ]
}
```

### `dashboard.html` (Minimal Example)

```html
<div ng-controller="BookManagerDashboardController as vm">
  <h2>Book Manager</h2>
  <button ng-click="vm.newBook()">Add Book</button>
  <table>
    <tr ng-repeat="book in vm.books">
      <td>{{book.title}}</td>
      <td>{{book.author}}</td>
      <td>{{book.year}}</td>
      <td>
        <button ng-click="vm.editBook(book)">Edit</button>
        <button ng-click="vm.deleteBook(book.id)">Delete</button>
      </td>
    </tr>
  </table>
  <!-- Add/Edit Form -->
  <div ng-if="vm.editing">
    <form ng-submit="vm.saveBook()">
      <input ng-model="vm.currentBook.title" placeholder="Title" required />
      <input ng-model="vm.currentBook.author" placeholder="Author" required />
      <input ng-model="vm.currentBook.year" placeholder="Year" required type="number"/>
      <input ng-model="vm.currentBook.isbn" placeholder="ISBN" required />
      <button type="submit">Save</button>
      <button type="button" ng-click="vm.cancel()">Cancel</button>
    </form>
  </div>
</div>
```

### `dashboard.controller.js`

```js
angular.module("umbraco")
.controller("BookManagerDashboardController", function($scope, $http) {
    var vm = this;
    vm.books = [];
    vm.editing = false;
    vm.currentBook = {};

    vm.loadBooks = function() {
        $http.get("/umbraco/backoffice/api/BookApi/GetAll").then(function(res) {
            vm.books = res.data;
        });
    };

    vm.newBook = function() {
        vm.editing = true;
        vm.currentBook = {};
    };

    vm.editBook = function(book) {
        vm.editing = true;
        vm.currentBook = angular.copy(book);
    };

    vm.saveBook = function() {
        $http.post("/umbraco/backoffice/api/BookApi/PostSave", vm.currentBook).then(function() {
            vm.editing = false;
            vm.loadBooks();
        });
    };

    vm.deleteBook = function(id) {
        $http.post("/umbraco/backoffice/api/BookApi/PostDelete", { id: id }).then(function() {
            vm.loadBooks();
        });
    };

    vm.cancel = function() {
        vm.editing = false;
    };

    vm.loadBooks();
});
```

---

## 8️⃣ Optional: Public Route (`Custom Routing`)

Expose a public `/books` endpoint (optional).

```csharp
using System.Collections.Generic;
using System.Web.Http;
using YourNamespace.Models;
using YourNamespace.Services;

public class BooksPublicController : UmbracoApiController
{
    private readonly BookService _service;
    public BooksPublicController(BookService service)
    {
        _service = service;
    }

    [HttpGet]
    public IEnumerable<Book> GetAllBooks() => _service.GetAll();
}
```

Register a route for `/umbraco/api/BooksPublic/GetAllBooks`.

---

## 9️⃣ Dependency Injection

Already done via Composer and constructor injection (see above).

---

## ✅ Summary

This covers:

* **Custom Controller:** Handles API CRUD
* **Custom Service:** Business logic, CRUD ops
* **Repository (NPoco):** Data layer, direct SQL
* **Custom Routing:** Optional public API
* **Dashboard UI:** Dynamic AngularJS form, CRUD UI
* **Composer:** Registers everything, runs migration
* **Dependency Injection:** All layers injected properly

---

# 📚 Build a Custom Book Management Dashboard in Umbraco 8

---

## 🏁 Introduction & Goal

You’re building a *Book Management App* for your library client. They want to manage their book catalog directly from Umbraco’s backoffice, but **outside the content tree**—with a modern AngularJS dashboard.
You’ll store book data in a custom database table, create a repository for database access (NPoco), expose an API for the UI, manage everything through a service, and register all with dependency injection and a composer.
Finally, you’ll tie it all together with a custom dashboard in Umbraco’s UI.

---

## 🛠️ 1. **Create the Book Model**

File: `/Models/Book.cs`

```csharp
namespace YourNamespace.Models
{
    public class Book
    {
        public int Id { get; set; }
        public string Title { get; set; }
        public string Author { get; set; }
        public int Year { get; set; }
        public string ISBN { get; set; }
    }
}
```

*This is the shape of your book object, and will also become your table schema.*

---

## 🗄️ 2. **Database Table Migration**

File: `/Migrations/CreateBookTableMigration.cs`

```csharp
using Umbraco.Core.Migrations;

namespace YourNamespace.Migrations
{
    public class CreateBookTableMigration : MigrationBase
    {
        public CreateBookTableMigration(IMigrationContext context) : base(context) { }

        public override void Migrate()
        {
            if (!TableExists("Books"))
            {
                Create.Table("Books")
                    .WithColumn("Id").AsInt32().PrimaryKey("PK_Books_Id").Identity()
                    .WithColumn("Title").AsString(255)
                    .WithColumn("Author").AsString(255)
                    .WithColumn("Year").AsInt32()
                    .WithColumn("ISBN").AsString(50)
                    .Do();
            }
        }
    }
}
```

*This code runs on startup to create your custom `Books` table.*

---

## 🏢 3. **Repository: Database Layer**

File: `/Repositories/BookRepository.cs`

```csharp
using NPoco;
using Umbraco.Core.Scoping;
using YourNamespace.Models;
using System.Collections.Generic;

namespace YourNamespace.Repositories
{
    public class BookRepository
    {
        private readonly IScopeProvider _scopeProvider;
        public BookRepository(IScopeProvider scopeProvider) { _scopeProvider = scopeProvider; }

        public IEnumerable<Book> GetAll()
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                return scope.Database.Fetch<Book>("SELECT * FROM Books");
            }
        }

        public Book GetById(int id)
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                return scope.Database.SingleOrDefault<Book>("SELECT * FROM Books WHERE Id = @0", id);
            }
        }

        public void Insert(Book book)
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                scope.Database.Insert(book);
                scope.Complete();
            }
        }

        public void Update(Book book)
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                scope.Database.Update(book);
                scope.Complete();
            }
        }

        public void Delete(int id)
        {
            using (var scope = _scopeProvider.CreateScope())
            {
                scope.Database.Execute("DELETE FROM Books WHERE Id = @0", id);
                scope.Complete();
            }
        }
    }
}
```

*All SQL is isolated here for clean separation and testability.*

---

## 🧠 4. **Service: Business Logic Layer**

File: `/Services/BookService.cs`

```csharp
using System.Collections.Generic;
using YourNamespace.Models;
using YourNamespace.Repositories;

namespace YourNamespace.Services
{
    public class BookService
    {
        private readonly BookRepository _repo;
        public BookService(BookRepository repo) { _repo = repo; }

        public IEnumerable<Book> GetAll() => _repo.GetAll();
        public Book GetById(int id) => _repo.GetById(id);
        public void Add(Book book) => _repo.Insert(book);
        public void Update(Book book) => _repo.Update(book);
        public void Delete(int id) => _repo.Delete(id);
    }
}
```

*This is where any complex business rules go. For now, it passes through to the repo.*

---

## 🌐 5. **API Controller**

File: `/Controllers/BookApiController.cs`

```csharp
using System.Collections.Generic;
using System.Web.Http;
using Umbraco.Web.WebApi;
using YourNamespace.Models;
using YourNamespace.Services;

namespace YourNamespace.Controllers
{
    public class BookApiController : UmbracoAuthorizedApiController
    {
        private readonly BookService _service;
        public BookApiController(BookService service) { _service = service; }

        [HttpGet]
        public IEnumerable<Book> GetAll() => _service.GetAll();

        [HttpGet]
        public Book GetById(int id) => _service.GetById(id);

        [HttpPost]
        public void PostSave(Book book)
        {
            if (book.Id == 0)
                _service.Add(book);
            else
                _service.Update(book);
        }

        [HttpPost]
        public void PostDelete([FromBody] int id) => _service.Delete(id);
    }
}
```

*All CRUD endpoints for the AngularJS UI.*

---

## 🔌 6. **Register Everything with a Composer**

File: `/Composers/BookManagerComposer.cs`

```csharp
using Umbraco.Core;
using Umbraco.Core.Composing;
using Umbraco.Core.Migrations;
using Umbraco.Core.Scoping;
using YourNamespace.Repositories;
using YourNamespace.Services;
using YourNamespace.Migrations;

namespace YourNamespace.Composers
{
    public class BookManagerComposer : IUserComposer
    {
        public void Compose(Composition composition)
        {
            composition.Register<BookRepository>(Lifetime.Singleton);
            composition.Register<BookService>(Lifetime.Singleton);
            composition.Components().Append<BookMigrationComponent>();
        }
    }

    public class BookMigrationComponent : IComponent
    {
        private readonly IMigrationBuilder _migrationBuilder;
        private readonly IScopeProvider _scopeProvider;

        public BookMigrationComponent(IMigrationBuilder migrationBuilder, IScopeProvider scopeProvider)
        {
            _migrationBuilder = migrationBuilder;
            _scopeProvider = scopeProvider;
        }

        public void Initialize()
        {
            var migrationPlan = new MigrationPlan("BookTable");
            migrationPlan.From(string.Empty).To<CreateBookTableMigration>("create-book-table");
            var upgrader = new Upgrader(migrationPlan);
            upgrader.Execute(_migrationBuilder, _scopeProvider);
        }

        public void Terminate() { }
    }
}
```

*This registers your repository, service, and ensures the migration runs.*

---

## 🎛️ 7. **App\_Plugins: The Dashboard UI**

**Folder:** `/App_Plugins/BookManager/`

### `package.manifest`

```json
{
  "dashboards": [
    {
      "alias": "bookManagerDashboard",
      "view": "/App_Plugins/BookManager/dashboard/dashboard.html",
      "sections": ["content"],
      "weight": 10,
      "label": "Book Manager"
    }
  ]
}
```

### `/dashboard/dashboard.html`

```html
<div ng-controller="BookManagerDashboardController as vm">
  <h2>Book Manager</h2>
  <button class="btn" ng-click="vm.newBook()">Add Book</button>
  <table class="table">
    <tr>
      <th>Title</th><th>Author</th><th>Year</th><th>ISBN</th><th>Actions</th>
    </tr>
    <tr ng-repeat="book in vm.books">
      <td>{{book.title}}</td>
      <td>{{book.author}}</td>
      <td>{{book.year}}</td>
      <td>{{book.isbn}}</td>
      <td>
        <button class="btn btn-link" ng-click="vm.editBook(book)">Edit</button>
        <button class="btn btn-link" ng-click="vm.deleteBook(book.id)">Delete</button>
      </td>
    </tr>
  </table>

  <!-- Add/Edit Form -->
  <div ng-if="vm.editing">
    <form ng-submit="vm.saveBook()">
      <label>Title: <input ng-model="vm.currentBook.title" required /></label><br>
      <label>Author: <input ng-model="vm.currentBook.author" required /></label><br>
      <label>Year: <input ng-model="vm.currentBook.year" type="number" required /></label><br>
      <label>ISBN: <input ng-model="vm.currentBook.isbn" required /></label><br>
      <button type="submit" class="btn btn-success">Save</button>
      <button type="button" class="btn" ng-click="vm.cancel()">Cancel</button>
    </form>
  </div>
</div>
```

### `/dashboard/dashboard.controller.js`

```js
angular.module("umbraco")
.controller("BookManagerDashboardController", function($scope, $http) {
    var vm = this;
    vm.books = [];
    vm.editing = false;
    vm.currentBook = {};

    vm.loadBooks = function() {
        $http.get("/umbraco/backoffice/api/BookApi/GetAll").then(function(res) {
            vm.books = res.data;
        });
    };

    vm.newBook = function() {
        vm.editing = true;
        vm.currentBook = {};
    };

    vm.editBook = function(book) {
        vm.editing = true;
        vm.currentBook = angular.copy(book);
    };

    vm.saveBook = function() {
        $http.post("/umbraco/backoffice/api/BookApi/PostSave", vm.currentBook).then(function() {
            vm.editing = false;
            vm.loadBooks();
        });
    };

    vm.deleteBook = function(id) {
        $http.post("/umbraco/backoffice/api/BookApi/PostDelete", id).then(function() {
            vm.loadBooks();
        });
    };

    vm.cancel = function() {
        vm.editing = false;
    };

    vm.loadBooks();
});
```

---

## 🌎 8. **(Optional) Public API Route**

File: `/Controllers/BooksPublicController.cs`

```csharp
using System.Collections.Generic;
using System.Web.Http;
using Umbraco.Web.WebApi;
using YourNamespace.Models;
using YourNamespace.Services;

public class BooksPublicController : UmbracoApiController
{
    private readonly BookService _service;
    public BooksPublicController(BookService service) { _service = service; }

    [HttpGet]
    public IEnumerable<Book> GetAllBooks() => _service.GetAll();
}
```

*Now, anyone can fetch books at `/umbraco/api/BooksPublic/GetAllBooks`.*

---

## 📦 9. **(Optional) Wrap Up in a ZIP**

If you want a ZIP of all these files, just ask—I'll prep the full starter solution structure. You can then plug this into a new Umbraco 8 project and get started right away!

---

# 🎉 **You Did It!**

* **Custom Controller:** BookApiController (CRUD API)
* **Service:** BookService (business logic)
* **Repository:** BookRepository (NPoco/SQL)
* **Custom Routing:** Public endpoint for books
* **Dashboard UI:** Modern AngularJS interface
* **Composer:** Registers DI + migration
* **Dependency Injection:** Everywhere, clean code!

---

# 🆕 Advanced Features for the Book Manager

---

## 1️⃣ **Search and Paging (Backoffice UI + API)**

### **API Layer: Update the Controller and Service**

#### Update the Service

First, update your `BookService` and `BookRepository` to support paging and searching.

#### `/Repositories/BookRepository.cs`

```csharp
public (IEnumerable<Book> Books, int TotalCount) Search(string term, int page, int pageSize)
{
    using (var scope = _scopeProvider.CreateScope())
    {
        var where = string.IsNullOrWhiteSpace(term)
            ? ""
            : "WHERE Title LIKE @0 OR Author LIKE @0 OR ISBN LIKE @0";
        var query = $"SELECT * FROM Books {where} ORDER BY Id DESC OFFSET @1 ROWS FETCH NEXT @2 ROWS ONLY";
        var countQuery = $"SELECT COUNT(*) FROM Books {where}";

        var param = string.IsNullOrWhiteSpace(term) ? new object[] { } : new object[] { $"%{term}%" };

        var books = scope.Database.Fetch<Book>(query, param.Append((page - 1) * pageSize).Append(pageSize).ToArray());
        var count = scope.Database.ExecuteScalar<int>(countQuery, param);

        return (books, count);
    }
}
```

> **Note:** You may need to adjust the SQL syntax if your Umbraco instance runs on a non-SQL Server database.

#### `/Services/BookService.cs`

```csharp
public (IEnumerable<Book> Books, int TotalCount) Search(string term, int page, int pageSize)
    => _repo.Search(term, page, pageSize);
```

#### `/Controllers/BookApiController.cs`

```csharp
[HttpGet]
public object Search(string term = "", int page = 1, int pageSize = 10)
{
    var result = _service.Search(term, page, pageSize);
    return new
    {
        books = result.Books,
        totalCount = result.TotalCount
    };
}
```

---

### **AngularJS UI: Add Search & Paging**

#### `/dashboard/dashboard.html` (partial)

```html
<input ng-model="vm.searchTerm" ng-change="vm.searchBooks()" placeholder="Search books..." class="umb-search" />
<table class="table">
  <!-- ... as before ... -->
</table>

<ul class="pagination">
  <li ng-class="{disabled: vm.page === 1}">
    <a href ng-click="vm.goToPage(vm.page-1)">&laquo;</a>
  </li>
  <li ng-repeat="p in [].constructor(vm.totalPages) track by $index"
      ng-class="{active: $index+1 === vm.page}">
    <a href ng-click="vm.goToPage($index+1)">{{$index+1}}</a>
  </li>
  <li ng-class="{disabled: vm.page === vm.totalPages}">
    <a href ng-click="vm.goToPage(vm.page+1)">&raquo;</a>
  </li>
</ul>
```

#### `/dashboard/dashboard.controller.js` (extended)

```js
angular.module("umbraco")
.controller("BookManagerDashboardController", function($scope, $http) {
    var vm = this;
    vm.books = [];
    vm.editing = false;
    vm.currentBook = {};
    vm.searchTerm = "";
    vm.page = 1;
    vm.pageSize = 10;
    vm.totalCount = 0;
    vm.totalPages = 1;

    vm.searchBooks = function() {
        $http.get("/umbraco/backoffice/api/BookApi/Search", {
            params: {
                term: vm.searchTerm,
                page: vm.page,
                pageSize: vm.pageSize
            }
        }).then(function(res) {
            vm.books = res.data.books;
            vm.totalCount = res.data.totalCount;
            vm.totalPages = Math.ceil(vm.totalCount / vm.pageSize);
        });
    };

    vm.goToPage = function(page) {
        if (page < 1 || page > vm.totalPages) return;
        vm.page = page;
        vm.searchBooks();
    };

    // Override loadBooks to use search
    vm.loadBooks = function() {
        vm.page = 1;
        vm.searchBooks();
    };

    // Call search on start
    vm.loadBooks();

    // The rest (edit, new, save, delete, cancel) remain as before
});
```

---

## 2️⃣ **Export Feature (CSV Download)**

### **API Endpoint: Export as CSV**

Add an endpoint to your API controller.

#### `/Controllers/BookApiController.cs`

```csharp
[HttpGet]
public HttpResponseMessage ExportCsv()
{
    var books = _service.GetAll();
    var sb = new StringBuilder();
    sb.AppendLine("Id,Title,Author,Year,ISBN");
    foreach(var book in books)
        sb.AppendLine($"{book.Id},\"{book.Title}\",\"{book.Author}\",{book.Year},\"{book.ISBN}\"");

    var result = new HttpResponseMessage(HttpStatusCode.OK)
    {
        Content = new StringContent(sb.ToString(), Encoding.UTF8, "text/csv")
    };
    result.Content.Headers.ContentDisposition = new System.Net.Http.Headers.ContentDispositionHeaderValue("attachment")
    {
        FileName = "books-export.csv"
    };
    return result;
}
```

### **AngularJS: Download Button**

Add to your HTML:

```html
<button class="btn" ng-click="vm.exportBooks()">Export CSV</button>
```

Add to your controller:

```js
vm.exportBooks = function() {
    var url = "/umbraco/backoffice/api/BookApi/ExportCsv";
    window.open(url, '_blank');
};
```

---

## 🚀 **Result**

* **Search**: Type in the box to filter by title, author, or ISBN.
* **Paging**: Use pagination to browse large book catalogs.
* **Export**: Click “Export CSV” to download the full book list for Excel or reports.

---

## 1️⃣ **Check User Role in the API Controller**

Umbraco 8 exposes the current backoffice user via `UmbracoContext.Security.CurrentUser`.

#### Example: Only allow “admin” group to export or delete

```csharp
using Umbraco.Core.Security; // Needed for CurrentUser

[HttpPost]
public IHttpActionResult PostDelete([FromBody] int id)
{
    var user = UmbracoContext.Security.CurrentUser;
    if (!user.Groups.Any(g => g.Alias == "admin"))
        return Unauthorized();

    _service.Delete(id);
    return Ok();
}

[HttpGet]
public HttpResponseMessage ExportCsv()
{
    var user = UmbracoContext.Security.CurrentUser;
    if (!user.Groups.Any(g => g.Alias == "admin"))
        return Request.CreateResponse(HttpStatusCode.Forbidden, "Not allowed.");

    // ...rest of the export code...
}
```

* The default built-in group is “admin”, but you can check for any custom group alias.
* You can also allow multiple groups by checking with `.Any(g => allowedGroups.Contains(g.Alias))`.

---

## 2️⃣ **Show/Hide Actions in AngularJS UI**

You can expose the current user’s groups via a new API endpoint.

#### **Add to API Controller**

```csharp
[HttpGet]
public IEnumerable<string> GetCurrentUserGroups()
{
    var user = UmbracoContext.Security.CurrentUser;
    return user.Groups.Select(g => g.Alias);
}
```

#### **In AngularJS controller**

Add a property for permissions:

```js
vm.userGroups = [];

vm.checkPermissions = function() {
    $http.get("/umbraco/backoffice/api/BookApi/GetCurrentUserGroups").then(function(res) {
        vm.userGroups = res.data;
    });
};
vm.checkPermissions();

vm.canDelete = function() {
    return vm.userGroups.indexOf('admin') !== -1;
};
vm.canExport = function() {
    return vm.userGroups.indexOf('admin') !== -1;
};
```

#### **In HTML**

```html
<button class="btn" ng-if="vm.canExport()" ng-click="vm.exportBooks()">Export CSV</button>
<!-- ... -->
<button class="btn btn-link" ng-if="vm.canDelete()" ng-click="vm.deleteBook(book.id)">Delete</button>
```

---

## 3️⃣ **(Optional) Block All Endpoint Access for Non-Admins**

For *full* endpoint protection, you can use Umbraco’s `UserAuthorizeAttribute` and a custom attribute, or check at the start of every protected action as shown above.

Example: Custom Authorize Attribute

```csharp
public class AdminOnlyAttribute : AuthorizeAttribute
{
    protected override bool IsAuthorized(HttpActionContext actionContext)
    {
        var user = Umbraco.Web.Composing.Current.UmbracoContext.Security.CurrentUser;
        return user != null && user.Groups.Any(g => g.Alias == "admin");
    }
}
```

Then decorate your controller actions:

```csharp
[AdminOnly]
public IHttpActionResult PostDelete([FromBody] int id) { ... }
```

---

## ✅ **Summary**

* **Backend:** Only users in the “admin” group can export/delete books.
* **Frontend:** UI only shows Export/Delete to admins.
* **You can extend this** for any group/permission logic needed.

---

# 🎚️ Granular Permissions: Step-by-Step

### You’ll need:

* A **configuration file** (for easy mapping of which group can do what)
* API controller logic to check permissions **per action**
* AngularJS UI that asks the API what the user can do

---

## 1️⃣ **Create a Permission Configuration**

Let’s keep things flexible:
Create `/App_Plugins/BookManager/permissions.config.json` in your solution.

```json
{
  "add": ["admin", "editor"],
  "edit": ["admin", "editor"],
  "delete": ["admin"],
  "export": ["admin", "manager"]
}
```

*You can update this file to add more roles/groups per action anytime!*

---

## 2️⃣ **Helper Class for Permission Checks**

Create a helper to read the config file and check if the current user can perform a given action.

**/Helpers/PermissionHelper.cs**

```csharp
using Newtonsoft.Json;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using Umbraco.Core.Composing;
using Umbraco.Web;

namespace YourNamespace.Helpers
{
    public static class PermissionHelper
    {
        private static Dictionary<string, List<string>> _permissions;

        public static void LoadPermissions()
        {
            var configPath = System.Web.Hosting.HostingEnvironment.MapPath("~/App_Plugins/BookManager/permissions.config.json");
            var json = File.ReadAllText(configPath);
            _permissions = JsonConvert.DeserializeObject<Dictionary<string, List<string>>>(json);
        }

        public static bool UserHasPermission(string action, IEnumerable<string> userGroups)
        {
            if (_permissions == null) LoadPermissions();
            if (!_permissions.ContainsKey(action)) return false;
            return userGroups.Any(g => _permissions[action].Contains(g));
        }
    }
}
```

---

## 3️⃣ **API Controller: Permission Checks Per Action**

Update each endpoint to check permissions by action name:

```csharp
using YourNamespace.Helpers; // Add this using

[HttpGet]
public object GetPermissions()
{
    var user = UmbracoContext.Security.CurrentUser;
    var groups = user.Groups.Select(g => g.Alias);

    return new
    {
        add = PermissionHelper.UserHasPermission("add", groups),
        edit = PermissionHelper.UserHasPermission("edit", groups),
        delete = PermissionHelper.UserHasPermission("delete", groups),
        export = PermissionHelper.UserHasPermission("export", groups)
    };
}

[HttpPost]
public IHttpActionResult PostSave(Book book)
{
    var user = UmbracoContext.Security.CurrentUser;
    var groups = user.Groups.Select(g => g.Alias);

    if (book.Id == 0 && !PermissionHelper.UserHasPermission("add", groups))
        return Unauthorized();

    if (book.Id != 0 && !PermissionHelper.UserHasPermission("edit", groups))
        return Unauthorized();

    if (book.Id == 0)
        _service.Add(book);
    else
        _service.Update(book);

    return Ok();
}

[HttpPost]
public IHttpActionResult PostDelete([FromBody] int id)
{
    var user = UmbracoContext.Security.CurrentUser;
    var groups = user.Groups.Select(g => g.Alias);

    if (!PermissionHelper.UserHasPermission("delete", groups))
        return Unauthorized();

    _service.Delete(id);
    return Ok();
}

[HttpGet]
public HttpResponseMessage ExportCsv()
{
    var user = UmbracoContext.Security.CurrentUser;
    var groups = user.Groups.Select(g => g.Alias);

    if (!PermissionHelper.UserHasPermission("export", groups))
        return Request.CreateResponse(HttpStatusCode.Forbidden, "Not allowed.");

    // ...export code as before...
}
```

---

## 4️⃣ **AngularJS UI: Query Permissions, Adjust UI**

**In your AngularJS controller:**

```js
vm.permissions = { add: false, edit: false, delete: false, export: false };

vm.getPermissions = function() {
    $http.get("/umbraco/backoffice/api/BookApi/GetPermissions").then(function(res) {
        vm.permissions = res.data;
    });
};
vm.getPermissions();

vm.canAdd = function() { return vm.permissions.add; };
vm.canEdit = function() { return vm.permissions.edit; };
vm.canDelete = function() { return vm.permissions.delete; };
vm.canExport = function() { return vm.permissions.export; };
```

**In your dashboard.html:**

```html
<button class="btn" ng-if="vm.canAdd()" ng-click="vm.newBook()">Add Book</button>
<button class="btn" ng-if="vm.canExport()" ng-click="vm.exportBooks()">Export CSV</button>

<!-- Table -->
<tr ng-repeat="book in vm.books">
  <!-- ... -->
  <td>
    <button class="btn btn-link" ng-if="vm.canEdit()" ng-click="vm.editBook(book)">Edit</button>
    <button class="btn btn-link" ng-if="vm.canDelete()" ng-click="vm.deleteBook(book.id)">Delete</button>
  </td>
</tr>
```

---

## ✅ **Recap**

* **permissions.config.json** controls allowed groups for each action
* **PermissionHelper** centralizes all permission logic
* **API controller** checks permission per action for *every* call
* **Frontend** queries and hides/disables UI elements as appropriate

This pattern is clean, maintainable, and scalable.
Update the config file—no code deploy needed for permission tweaks!
