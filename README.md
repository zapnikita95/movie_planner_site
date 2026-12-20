# Movie Planner — Web application

Movie Planner is a movie and TV tracking service for building a personal or shared watchlist, scheduling viewing sessions, saving cinema tickets and tracking episode progress.

**Live product:** [movie-planner.ru](https://movie-planner.ru)

## Features

- Search and discover films and TV series, with detailed film cards.
- Personal and shared libraries, watchlists, ratings, plans and series progress.
- Web account and onboarding, with integrations for the Telegram app and browser extension.

## Repository

This repository contains the web interface, built in JavaScript, HTML and CSS.

- `index.html` — public landing and account interface.
- `style.css` — visual styles and responsive layouts.
- `app.js` — client-side application logic, search, authentication and API integration.
- `images/` — product imagery and screenshots.

To preview the static files locally, run a simple HTTP server from the repository root and open `http://localhost:8000`:

```bash
python -m http.server 8000
```

The full application uses the Movie Planner backend (including the `/api/site/*` API); the static preview alone is not a standalone backend or a replacement for a signed-in account.

## Deployment

The web interface can be deployed on a static hosting service. In production, the frontend uses the same-origin API on movie-planner.ru.

The optional backend environment variables `CHROME_EXTENSION_URL` and `OPERA_EXTENSION_URL` configure the extension-store links shown in the web account.

- [Chrome extension](https://chromewebstore.google.com/detail/movie-planner-bot/fldeclcfcngcjphhklommcebkpfipdol)
- [Telegram Mini App](https://t.me/movie_planner_bot/app)
- [Movie Planner MCP](https://github.com/zapnikita95/movie-planner-mcp)

## License

Copyright © 2026 Nikita Zaporozhets. All rights reserved. The code is proprietary; see [LICENSE](LICENSE).
