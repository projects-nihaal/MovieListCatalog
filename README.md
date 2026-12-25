# Movie List Catalog

A lightweight, single-file web app that takes a list of movie titles and fetches posters, release years, genres, ratings, synopses, and cast info (with hover portraits and TMDb links) from the TMDb API.

## Features
- Paste titles one per line or upload a `.txt` file.
- Supports optional release years in parentheses, e.g. `Inception (2010)`.
- Configurable request concurrency (1–12).
- Places "Not found" cards at the end of the grid.
- Hover over cast members to preview portraits and click to open their TMDb profile.

## Setup & Usage
1. Clone or download the repository.
2. Open `MovieListCatalog.html` in your browser.
3. Get a free API key from [The Movie Database (TMDb)](https://www.themoviedb.org/settings/api).
4. Paste your API key into the **API Key (TMDb)** field, enter movie titles (or click **Load Demo**), and click **Fetch**.

## Notes on Security
This app runs entirely client-side. Avoid hardcoding personal API keys in public repositories; for production or shared deployments, proxy requests through a backend so your key stays secret.
