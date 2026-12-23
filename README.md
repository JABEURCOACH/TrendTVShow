# TrendTVShow

A small React app to discover trending TV shows, built with data from **The Movie Database (TMDB)** API.

## Features

- Shows the trending TV show of the moment with its backdrop, rating and overview
- Search for any TV show by name
- Recommendations list for the selected show
- Five-star rating display

## Tech stack

React · JavaScript (ES6+) · Axios · CSS Modules · react-bootstrap-icons · TMDB API

## Project structure

```
src/
  api/           TMDB API calls (Axios)
  components/    Logo, SearchBar, TVShowDetail, TVShowList, TVShowListItem, FiveStarRating
  config.js      API base URLs
  App.jsx        main layout
```

## Getting started

1. Get a free API key from TMDB.
2. Create a `.env` file at the project root:

```
REACT_APP_TMDB_API_KEY=your_api_key_here
```

3. Install and run:

```bash
npm install
npm start
```

The app runs on http://localhost:3000.

## Author

**Houssem Eddine Jabeur**, Full-Stack JavaScript Developer (Node.js, Angular, TypeScript, MongoDB)
[LinkedIn](https://www.linkedin.com/in/jabeur-houssem)
