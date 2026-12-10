# Dashboard Admin

Admin dashboard front-end built with **Angular 21** and **Tailwind CSS 4**.

> 🚧 **Status: early development.** The project is currently a fresh Angular 21 workspace with Tailwind wired up. Pages, routes and the API connection are not built yet. The plan is to pair it with an **ASP.NET Core** backend and **SignalR** for real-time updates.

## Tech stack

| Layer | Tech |
|---|---|
| Framework | Angular 21 (standalone components, signals) |
| Styling | Tailwind CSS 4 (via `@tailwindcss/postcss`) |
| Unit tests | Vitest + jsdom |
| Language | TypeScript 5.9 |
| Package manager | npm 11 |
| Backend *(planned)* | ASP.NET Core + SignalR |

## Getting started

### Prerequisites

- **Node.js**: an LTS version supported by Angular 21 (see the [Angular version compatibility table](https://angular.dev/reference/versions))
- **npm 11** (pinned in `package.json` → `packageManager`)

### Install & run

```bash
git clone https://github.com/huanyd1/dashboard-admin.git
cd dashboard-admin
npm install
npm start
```

Then open <http://localhost:4200/>. The app reloads automatically when you change a source file.

## Scripts

| Command | What it does |
|---|---|
| `npm start` | Start the dev server (`ng serve`) |
| `npm run build` | Production build into `dist/` |
| `npm run watch` | Rebuild on change with the development configuration |
| `npm test` | Run unit tests with Vitest |

## Project structure

```
dashboard-admin/
├── public/              # Static assets (favicon, ...)
├── src/
│   ├── app/
│   │   ├── app.ts           # Root component
│   │   ├── app.html         # Root template
│   │   ├── app.config.ts    # App-wide providers (router, error listeners)
│   │   └── app.routes.ts    # Route definitions
│   ├── index.html
│   ├── main.ts          # Bootstrap entry point
│   └── styles.css       # Global styles (Tailwind import)
├── angular.json
└── package.json
```

## Code style

- Prettier: `printWidth: 100`, single quotes, Angular parser for `.html` files (configured in `package.json`)
- Indentation and line endings follow `.editorconfig`

## Author

**Đỗ Văn Huân** · Backend Engineer, Fintech / Payments · [GitHub](https://github.com/huanyd1)
