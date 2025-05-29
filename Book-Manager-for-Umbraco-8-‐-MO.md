

## Overview

The Book Manager is a custom backoffice dashboard for Umbraco 8 that allows administrators to manage a collection of books. It supports CRUD operations, search, pagination, validation, and CSV export.

Built with:

* **Umbraco 8** (C#, ASP.NET MVC, NPoco)
* **AngularJS** (v1.8.2)
* **W3.CSS** for lightweight styling

---

## Features

* List books with pagination
* Search by title, author, or ISBN
* Create, edit, delete book entries
* Client and server-side validation
* CSV export of book list

---

## 1. Data Model

**File**: `/Models/Book.cs`

```csharp
using System.ComponentModel.DataAnnotations;
using NPoco;

namespace HighlyDeveloped.Core.Models
{
    [TableName("Books")]
    [PrimaryKey("Id", AutoIncrement = true)]
    public class Book
    {
        public int Id { get; set; }

        [Required]
        [StringLength(150)]
        public string Title { get; set; }

        [Required]
        [StringLength(100)]
        public string Author { get; set; }

        [Range(1450, 2100)] // Reasonable year range for books
        public int Year { get; set; }

        [Required]
        [RegularExpression(@"^\d{3}-\d{10}$", ErrorMessage = "ISBN must be in the format 123-1234567890")]
        public string ISBN { get; set; }
    }
}
```

---

## 2. Migration

**File**: `/Migrations/BooksTableMigration.cs`

```csharp
[Migration("1.0.0", 1, "HighlyDeveloped")]
public class BooksTableMigration : MigrationBase
{
    public override void Migrate()
    {
        if (!_context.Database.TableExists("Books"))
        {
            Create.Table<Book>().Do();
        }
    }
}
```

---

## 3. Composer and Component

**Composer**: Registers the migration.

```csharp
[RuntimeLevel(MinLevel = RuntimeLevel.Run)]
public class BookComposer : IUserComposer
{
    public void Compose(Composition composition)
    {
        composition.Components().Append<BookComponent>();
    }
}
```

**Component**: Executes the migration.

```csharp
public class BookComponent : IComponent
{
    private readonly IMigrationPlanExecutor _executor;
    private readonly IScopeProvider _scopeProvider;

    public BookComponent(IMigrationPlanExecutor executor, IScopeProvider scopeProvider)
    {
        _executor = executor;
        _scopeProvider = scopeProvider;
    }

    public void Initialize()
    {
        var plan = new MigrationPlan("HighlyDeveloped");
        plan.From(string.Empty).To<BooksTableMigration>("books-table-migration");
        _executor.Execute(plan);
    }

    public void Terminate() { }
}
```

---

## 4. Repository

**File**: `/Repositories/BookRepository.cs`
Handles database queries and pagination.

```csharp
public IEnumerable<Book> GetAll() {...}
public Book GetById(int id) {...}
public void Insert(Book book) {...}
public void Update(Book book) {...}
public void Delete(int id) {...}
public (IEnumerable<Book> Books, int TotalCount) Search(string term, int page, int pageSize) {...}
```

---

## 5. Service Layer

**File**: `/Services/BookService.cs`
Handles business logic and validation.

```csharp
public IEnumerable<string> Validate(Book book) {...}
public void Save(Book book) {...}
public void Delete(int id) {...}
```

---

## 6. API Controller

**File**: `/Controllers/BookApiController.cs`
Used by the Angular frontend.

```csharp
[HttpGet] public IEnumerable<Book> GetAll() {...}
[HttpPost] public IActionResult PostSave([FromBody] Book book) {...}
[HttpPost] public IActionResult PostDelete([FromBody] int id) {...}
[HttpGet] public IActionResult Search(...) {...}
[HttpGet] public IActionResult ExportCsv() {...}
```

---

## 7. AngularJS Dashboard

### Manifest

**File**: `/App_Plugins/BookManager/package.manifest`

```json
{
  "dashboards": [
    {
      "alias": "bookManagerDashboard",
      "view": "/App_Plugins/BookManager/dashboard/dashboard.html",
      "sections": [ "content" ],
      "weight": 10,
      "label": "Book Manager"
    }
  ],
  "javascript": [
    "~/App_Plugins/BookManager/dashboard/dashboard.controller.js"
  ],
  "css": [
    "https://www.w3schools.com/w3css/5/w3.css",
    "~/App_Plugins/BookManager/dashboard/dashboard.css"
  ]
}
```

### HTML Template

**File**: `dashboard.html`
Contains:

* Book list table
* Search box and pagination
* Edit/create form with validation
* Export and cancel buttons

### AngularJS Controller

**File**: `dashboard.controller.js`

```js
.controller("BookManagerDashboardController", function ($scope, $http) {
  // vm setup
  // loadBooks, searchBooks, goToPage, editBook, saveBook, deleteBook, cancel, exportBooks
});
```

### Styles

**File**: `dashboard.css`
Custom styling for:

* Input field
* Validation messages
* Pagination controls

---

## 8. CSV Export

**Endpoint**: `/umbraco/backoffice/api/BookApi/ExportCsv`
Downloads a CSV file with all book data.

Implementation example:

```csharp
var sb = new StringBuilder();
sb.AppendLine("Id,Title,Author,Year,ISBN");
foreach (var book in books) {
    sb.AppendLine($"{book.Id},{book.Title},{book.Author},{book.Year},{book.ISBN}");
}
return File(Encoding.UTF8.GetBytes(sb.ToString()), "text/csv", "books.csv");
```

---

## 9. Validation Summary

* Required fields: Title, Author, Year, ISBN
* ISBN format: `123-1234567890`
* Year: between 1450 and 2100
* Server-side validation using the service layer
* Client-side validation using AngularJS

---



