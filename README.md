# Portfolio

## Table of Contents

1. [Mobile Applications](#mobile-applications)
2. [Desktop Applications](#desktop-applications)
3. [Tech Stack](#tech-stack)
4. [Patterns and Practices](#patterns-and-practices)

## Mobile Applications

| Project | Description | Tech stack | Platform | Year |
| ------ | ------ | ------ | ------ | ------ |
| [**Urbexer**](https://github.com/KarolJaneczko/Urbexer) | Map of urban-exploration spots with reviews, rankings and user profiles. 7-person university team project; I worked on the mobile app. | Xamarin.Forms, ASP.NET Core 6, EF Core, JWT | Android | 2022 |
| [**Art-Critique**](https://github.com/KarolJaneczko/Art-Critique) | Community app for sharing, rating and reviewing artworks. Bachelor's thesis. | .NET MAUI 7, ASP.NET Core 6, EF Core, MySQL | Android | 2023 |

## Desktop Applications

| Project | Description | Tech stack | Platform | Year |
| ------ | ------ | ------ | ------ | ------ |
| [**MuSync**](https://github.com/KarolJaneczko/MuSync) | Backup of a Tidal music account in a local database: playlists with a history of changes, followed artists and saved releases. Rebuilds one playlist with the songs of all the others and lists the releases of followed artists that are not saved yet. Personal project. | WPF (.NET 10), EF Core 10, SQLite, Tidal API | Windows | 2026 |

## Tech Stack

### Languages

| Language | Projects |
| ------ | ------ |
| C# | Urbexer, Art-Critique, MuSync |
| XAML | Urbexer, Art-Critique, MuSync |

### Frameworks

| Framework | Projects |
| ------ | ------ |
| Xamarin.Forms 5 (Android) | Urbexer |
| .NET MAUI (.NET 7, Android) | Art-Critique |
| WPF (.NET 10, Windows) | MuSync |
| ASP.NET Core Web API (.NET 6) | Art-Critique |
| Entity Framework Core 7 / 10 | Art-Critique, MuSync |

### Libraries

| Library | Used for | Projects |
| ------ | ------ | ------ |
| Xamarin.Essentials / .NET MAUI Essentials | Geolocation, media picker, preferences, browser and launcher | Urbexer, Art-Critique |
| Xamarin Community Toolkit / .NET MAUI Community Toolkit | Expander controls | Urbexer, Art-Critique |
| Xam.Plugin.Connectivity, Xam.Plugins.Settings | Offline detection, persisted user session | Urbexer |
| Newtonsoft.Json | JSON for REST API calls | Urbexer, Art-Critique |
| MailKit / MimeKit | Account activation e-mails over SMTP | Art-Critique |
| Swashbuckle (Swagger / OpenAPI) | API documentation and manual testing | Art-Critique |
| Microsoft.Extensions (Hosting, Options, Logging, Http) | Generic Host, typed settings, logging and HTTP client factory in a desktop app | MuSync |
| System.Text.Json | JSON:API responses with a custom converter, token cache | MuSync |
| xUnit v3 | Automated tests on Microsoft.Testing.Platform | MuSync |

### Databases and Tools

| Tool | Projects |
| ------ | ------ |
| MySQL (MySql.EntityFrameworkCore) | Art-Critique |
| SQLite (Microsoft.EntityFrameworkCore.Sqlite) | MuSync |
| Git, GitHub | Urbexer, Art-Critique, MuSync |
| JetBrains Rider | MuSync |

## Patterns and Practices

| Pattern / practice | How | Projects |
| ------ | ------ | ------ |
| MVVM | One ViewModel per page, `INotifyPropertyChanged` base class, commands and data binding | Urbexer, Art-Critique |
| Shell navigation | Routes registered in `AppShell`, page parameters passed with `QueryProperty` | Urbexer, Art-Critique |
| Dependency injection | Services and pages registered in `MauiProgram`; API services in the ASP.NET Core container; a WPF app composed by the Generic Host | Art-Critique, MuSync |
| Pluggable functionalities | Each feature implements `IFunctionality` and is registered in the container; the window builds its menu, views and run options from the registrations | MuSync |
| Layered back end | Controllers → service interfaces → EF Core `DbContext` | Art-Critique |
| Layered solution | App → Tidal integration → core (entities, database) → shared contracts, one project each | MuSync |
| Reader and writer services | A sync service only orchestrates: a reader fetches from the API, a writer saves to the database or back to Tidal. One run does the selected syncs in order, and an error ends only the sync it occurs in | MuSync |
| Database-first EF Core | `DbContext` and entities scaffolded from the MySQL schema | Art-Critique |
| Code-first EF Core | Schema created from the model on first use (`EnsureCreated`), UTC and enum-to-text converters | MuSync |
| General and platform tables | General tables hold what any platform knows, `Tidal_` tables what only Tidal does, so a new integration adds tables, not columns | MuSync |
| Unit of work | Short-lived `DbContext` and one `SaveChanges` per write; releases are removed from Tidal only after it commits | MuSync |
| Change history | Playlists diffed against the stored state on each sync (songs as a multiset, order by longest common subsequence), changes saved as history rows and listed in the log | MuSync |
| REST client service | One service wraps the HTTP calls and the JSON mapping of API models | Urbexer, Art-Critique, MuSync |
| HTTP handler pipeline | `DelegatingHandler`s add the access token, renew it after a 401 and retry 429 and 5xx responses with backoff | MuSync |
| JSON:API paging | `links.next` followed page by page as an `IAsyncEnumerable`, related resources resolved from `included` | MuSync |
| OAuth 2.0 with PKCE | Authorization Code flow in the browser, redirect caught by a local `HttpListener`, token cached and refreshed | MuSync |
| Uniform API responses | `ApiResponse` envelope (success, title, message, data) with one try/catch wrapper in the API and in the app | Art-Critique |
| Typed app exceptions | Custom exception with an error type or HTTP status, shown to the user as an alert or in the log box | Urbexer, Art-Critique, MuSync |
| Input validation | Regex checks of e-mail, login, password and links before calling the API | Urbexer, Art-Critique |
| Validated settings | One options class per section, validated when read, unknown keys rejected; overridden by a local file and environment variables | MuSync |
| Local session state | Login, token and browsing history kept in app preferences | Urbexer, Art-Critique |
| Async/await | Async EF Core queries and HTTP calls end to end; in MuSync a run can be cancelled from the UI | Art-Critique, MuSync |
| Responsive UI | Log lines flushed to the UI in batches, EF Core warmed up in the background after start | MuSync |
| Logging to the database | Custom `ILoggerProvider` feeds the log box and saves the warnings and errors of each run, and crashes, to SQLite; log scopes name the sync a line comes from | MuSync |
| WPF theme | Colours, typography and animated control templates in merged resource dictionaries; per-monitor DPI awareness | MuSync |
| Automated tests | Each test gets a temporary SQLite file of its own; expected tables derived from the EF Core model; the syncs run against a fake `HttpMessageHandler` | MuSync |
| Shared build settings | Central package versions, nullable warnings as errors, code style checked in the build and kept by a shared Rider cleanup profile | MuSync |
| Docs in the repository | [Developer guide](https://github.com/KarolJaneczko/MuSync/blob/main/docs/development.md), [API notes](https://github.com/KarolJaneczko/MuSync/blob/main/docs/tidal-api.md) and [performance notes](https://github.com/KarolJaneczko/MuSync/blob/main/docs/performance-notes.md) with the reasons behind the decisions | MuSync |
