Reference:
- https://learn.microsoft.com/en-us/aspnet/core/blazor/blazor-ef-core?view=aspnetcore-8.0

Packages:
- `Microsoft.EntityFramework.Core`

In `program.cs`:
```
builder.Services.AddDbContext<ApplicationDbContext>(options =>
  options.UseSqlServer(ConfigurationBinder.GetConnectionString("Default")));
```