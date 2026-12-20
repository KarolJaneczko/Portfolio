# Portfolio

## Table of Contents

1. [Mobile Applications](#mobile-applications)
2. [Tech Stack](#tech-stack)
3. [Patterns and Practices](#patterns-and-practices)

## Mobile Applications

| Project | Description | Tech stack | Platform | Year |
| ------ | ------ | ------ | ------ | ------ |
| [**Urbexer**](https://github.com/KarolJaneczko/Urbexer) | Map of urban-exploration spots with reviews, rankings and user profiles. 7-person university team project; I worked on the mobile app. | Xamarin.Forms, ASP.NET Core 6, EF Core, JWT | Android | 2022 |
| [**Art-Critique**](https://github.com/KarolJaneczko/Art-Critique) | Community app for sharing, rating and reviewing artworks. Bachelor's thesis. | .NET MAUI 7, ASP.NET Core 6, EF Core, MySQL | Android | 2023 |

## Tech Stack

What I used myself in the projects above. Urbexer was a team project: only my part, the mobile app, counts here; its Web API was written by teammates.

### Languages

| Language | Projects |
| ------ | ------ |
| C# | Urbexer, Art-Critique |
| XAML | Urbexer, Art-Critique |

### Frameworks

| Framework | Projects |
| ------ | ------ |
| Xamarin.Forms 5 (Android) | Urbexer |
| .NET MAUI (.NET 7, Android) | Art-Critique |
| ASP.NET Core Web API (.NET 6) | Art-Critique |
| Entity Framework Core 7 | Art-Critique |

### Libraries

| Library | Used for | Projects |
| ------ | ------ | ------ |
| Xamarin.Essentials / .NET MAUI Essentials | Geolocation, media picker, preferences, browser and launcher | Urbexer, Art-Critique |
| Xamarin Community Toolkit / .NET MAUI Community Toolkit | Expander controls | Urbexer, Art-Critique |
| Xam.Plugin.Connectivity, Xam.Plugins.Settings | Offline detection, persisted user session | Urbexer |
| Newtonsoft.Json | JSON for REST API calls | Urbexer, Art-Critique |
| MailKit / MimeKit | Account activation e-mails over SMTP | Art-Critique |
| Swashbuckle (Swagger / OpenAPI) | API documentation and manual testing | Art-Critique |

### Databases and Tools

| Tool | Projects |
| ------ | ------ |
| MySQL (MySql.EntityFrameworkCore) | Art-Critique |
| Git, GitHub | Urbexer, Art-Critique |

## Patterns and Practices

| Pattern / practice | How | Projects |
| ------ | ------ | ------ |
| MVVM | One ViewModel per page, `INotifyPropertyChanged` base class, commands and data binding | Urbexer, Art-Critique |
| Shell navigation | Routes registered in `AppShell`, page parameters passed with `QueryProperty` | Urbexer, Art-Critique |
| Dependency injection | Services and pages registered in `MauiProgram`; API services in the ASP.NET Core container | Art-Critique |
| Layered back end | Controllers → service interfaces → EF Core `DbContext` | Art-Critique |
| Database-first EF Core | `DbContext` and entities scaffolded from the MySQL schema | Art-Critique |
| REST client service | One service wraps the HTTP calls and the JSON mapping of API models | Urbexer, Art-Critique |
| Uniform API responses | `ApiResponse` envelope (success, title, message, data) with one try/catch wrapper in the API and in the app | Art-Critique |
| Typed app exceptions | Custom exception with an error type, shown to the user as an alert | Urbexer, Art-Critique |
| Input validation | Regex checks of e-mail, login, password and links before calling the API | Urbexer, Art-Critique |
| Local session state | Login, token and browsing history kept in app preferences | Urbexer, Art-Critique |
| Async/await | Async EF Core queries and HTTP calls end to end | Art-Critique |
