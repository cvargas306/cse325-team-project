# My Faves – A Centralized Streaming Tracker & Movie Hub

## Overview

My Faves is a Blazor app for organizing personal movie lists and saving your favorites. It also checks live streaming availability so you can see where a movie is available to stream, rent, or buy.

## Prerequisites

- .NET 10 SDK (`net10.0`, as specified in `MyFavesApp.csproj`)
- SQLite, using the `DefaultConnection` setting in `appsettings.json`
- An OMDb API key for movie search/details (`Omdb:ApiKey`)
- A Watchmode API key for US streaming locations (`Watchmode:ApiKey`)
- EF Core CLI tools for migrations:

  ```bash
  dotnet tool install --global dotnet-ef
  ```

## Setup & Run

From the repository root:

```bash
cd MyFavesApp
dotnet user-secrets init
dotnet user-secrets set "Omdb:ApiKey" "<your-OMDb-key>"
dotnet user-secrets set "Watchmode:ApiKey" "<your-Watchmode-key>"
dotnet ef database update
dotnet run
```

Open the local URL displayed in your terminal (e.g., `http://localhost:5000`). The SQLite database is configured by `ConnectionStrings:DefaultConnection` in `appsettings.json` as `Data/app.db`. The API keys are stored as user secrets with the exact configuration names used by the app.

## How to Use

1. Open the app and register with your email and password, or log in to an existing account.
2. Choose **Search movies**, enter a title, and press Enter or **Search**.
3. Open a result to view details and US streaming locations.
4. Create custom lists under **Your watchlists**, or add a movie to favorites and selected lists.
5. On the movie page, set **Want to Watch** or **Watched**, choose a 1–5 star rating, and optionally edit a private note.
6. Remove movies with **Remove** from a favorites/list page, or delete a custom watchlist from **Your watchlists**.