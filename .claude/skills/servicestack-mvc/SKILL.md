---
name: servicestack-mvc
description: Add or change ASP.NET Core MVC controllers and views that call ServiceStack APIs. Use when an action or .cshtml view needs to load data, submit a form, show API errors or require users to be signed in.
---

# ServiceStack MVC

`AGENTS.md` has the rules for this project. Follow it where it differs from this skill.

| Need | Use |
|---|---|
| Show data | `Gateway` in a controller, below |
| Simple form | A POST action, below |
| CRUD screens, grids or anything interactive | A Vue component, with the `servicestack-vue` skill |

Controllers are for HTML pages. Add JSON APIs as ServiceStack APIs instead, with the `servicestack-api` or `autoquery` skill.

## Controllers

Inherit `ServiceStackController`, which has a `Gateway` to call APIs with. This example uses the Bookings APIs, which not every project has:

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using MyApp.ServiceModel;
using ServiceStack;
using ServiceStack.Mvc;

namespace MyApp.Controllers;

public class RoomsController : ServiceStackController
{
    [HttpGet]
    public async Task<IActionResult> Index()
    {
        var api = await Gateway.ApiAsync(new QueryBookings { OrderByDesc = "Id", Take = 10 });
        ViewData["Error"] = api.Error?.Message;
        return View(api.Response?.Results ?? []);
    }

    [HttpGet]
    [Authorize(Roles = "Employee")]
    public IActionResult Create() => View();

    [HttpPost]
    [ValidateAntiForgeryToken]
    [Authorize(Roles = "Employee")]
    public async Task<IActionResult> Create(string name, RoomType roomType)
    {
        var api = await Gateway.ApiAsync(new CreateBooking {
            Name = name, RoomType = roomType, RoomNumber = 1, Cost = 100, BookingStartDate = DateTime.UtcNow,
        });
        if (api.Succeeded)
            return RedirectToAction(nameof(Index));

        ViewData["Error"] = api.Error?.Message;
        return View();
    }
}
```

- The gateway calls the API in-process as the current user, and runs its validation. Prefer it to using `Db` in a controller
- **The gateway doesn't check the API's auth attributes**, like `[ValidateHasRole]`. Add `[Authorize]` with the same roles to the action, otherwise anyone who can open it can use the API
- `ApiAsync()` doesn't throw. Check `api.Succeeded` or `api.Error`
- Query APIs return `Response.Results`. `Response.Total` is 0 unless you set `Include = "total"`
- Validation is on the Request DTO. Don't repeat it in the controller

## Views

`Views/Rooms/Index.cshtml`:

```html
@model List<MyApp.ServiceModel.Booking>

<h1>Rooms</h1>
<p>@ViewData["Error"]</p>
@foreach (var booking in Model)
{
    <p>@booking.Name, @booking.RoomType</p>
}
```

`Views/Rooms/Create.cshtml`:

```html
<form asp-action="Create" method="post">
    <p>@ViewData["Error"]</p>
    <input name="name" />
    <select name="roomType" asp-items="Html.GetEnumSelectList<MyApp.ServiceModel.RoomType>()"></select>
    <button type="submit">Save</button>
</form>
```

## Authentication

Protect an action with `[Authorize]` or `[Authorize(Roles = "Employee")]`. The API also needs its own `[ValidateHasRole]` attribute, which protects it from HTTP requests. Each only protects its own way in, so add both.
