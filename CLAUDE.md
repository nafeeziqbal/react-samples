# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a learning-focused React monorepo with three separate sample applications, each demonstrating progressively more complex patterns. All projects use Create React App (react-scripts 5) with React 18.

## Projects

| Project | Purpose |
|---|---|
| `AnimalPhotosLikeCounter/` | Basic useState, dynamic list rendering |
| `ImageSearchEngine/` | External API calls via axios, async/await |
| `BookReadingList/v1_non_persisted/` | CRUD with in-memory state, callback lifting |
| `BookReadingList/v2_persisted_local/` | CRUD with json-server REST backend |
| `BookReadingList/v3_using_context/` | Context API + custom hooks pattern |

## Commands

All commands must be run from the individual project directory (e.g., `cd AnimalPhotosLikeCounter`).

```bash
npm start          # Dev server on port 3000
npm test           # Jest in watch mode (use --watchAll=false for CI)
npm run build      # Production build
```

For BookReadingList v2 and v3, the backend must run alongside the app:
```bash
npm run server     # json-server on port 3001 (reads/writes src/db.json)
```

## Architecture

### State Management Progression

The BookReadingList project intentionally demonstrates three state management approaches with identical UI:

- **v1**: All state and CRUD handlers live in `App.js`, passed down as props. Shows the prop-drilling problem.
- **v2**: Same as v1 but replaces in-memory state with axios calls to `http://localhost:3001/books` (json-server). `useEffect` on mount fetches initial data.
- **v3**: Lifts state into a Context provider (`context/Books.js`). Components consume via a custom hook (`hooks/use-books-context.js`) instead of props. `useCallback` wraps `fetchBooks` to avoid stale closure issues in `useEffect`.

### ImageSearchEngine API Layer

`src/api.js` creates a pre-configured axios instance with the Unsplash API base URL and auth key. `App.js` calls this and stores results in state; `SearchBar` → `App` → `ImageList` → `ImageShow` is the data flow.

### Context Pattern (v3)

`context/Books.js` is the single source of truth: it holds `books` state, all async CRUD methods (axios calls), and exposes them via a `valueToShare` object on the Provider. The custom hook in `hooks/use-books-context.js` wraps `useContext(BooksContext)` with an error guard. `index.js` wraps `<App>` with `<Provider>`.
