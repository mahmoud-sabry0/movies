# 🎬 Movies App

A React movie browsing app powered by [The Movie Database (TMDB) API](https://www.themoviedb.org/documentation/api). Browse popular movies, search by title, page through results, and open a details page for any movie — with content shown in Arabic.

**Live demo:** [mahmoud-sabry0.github.io/movies](https://mahmoud-sabry0.github.io/movies/)

![Movies App screenshot](screenshot.png)

## Features

- 🔥 Browse **popular movies** from TMDB
- 🔍 **Search** movies by title from the navbar
- 📄 **Pagination** to move through result pages
- 🎞️ **Movie details** page (`/movie/:id`) with overview, release date, rating and links to the trailer / official homepage
- 🌐 Arabic content (`language=ar`)
- 📱 Responsive layout with React Bootstrap

## Tech Stack

| Area          | Tech                                   |
| ------------- | -------------------------------------- |
| UI            | React 18, React Bootstrap, Bootstrap 5 |
| State         | Redux, Redux Thunk, Redux Toolkit      |
| Routing       | React Router v6                        |
| HTTP          | Axios                                  |
| Pagination    | react-paginate                         |
| Data          | TMDB API                               |
| Tooling       | Create React App                       |

## Project Structure

```
src/
├── components/
│   ├── Navbar/            # Logo + search box
│   ├── Movieslist/        # Grid of movie cards + pagination
│   ├── Cardmovie/         # Single movie card
│   ├── Pagination/        # react-paginate wrapper
│   └── MovieDetails/      # Movie details page
├── redux/
│   ├── actione/           # Async actions: getAllMovie, getAllMovieSearch, getPage
│   ├── reducer/           # Movies reducer
│   ├── store/             # Redux store setup
│   └── types/             # Action types
├── imgs/                  # Static images
├── App.js                 # Routes: "/" and "/movie/:id"
└── index.js
```

## Getting Started

### Prerequisites

- Node.js 16+ and npm

### Run locally

```bash
git clone https://github.com/mahmoud-sabry0/movies.git
cd movies
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

### Available scripts

| Command         | Description                              |
| --------------- | ---------------------------------------- |
| `npm start`     | Run the app in development mode          |
| `npm test`      | Run tests in watch mode                  |
| `npm run build` | Build an optimized production bundle     |

## How It Works

1. On load, `getAllMovie` fetches popular movies from TMDB and stores them in Redux.
2. Typing in the navbar triggers `getAllMovieSearch`, which queries TMDB's search endpoint.
3. Changing the page calls `getPage` to load that page of results.
4. Clicking a movie card navigates to `/movie/:id`, where the details are fetched for that movie.

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB.

## Author

**Mahmoud Sabry** — [GitHub](https://github.com/mahmoud-sabry0)

## License

This project is licensed under the [MIT License](LICENSE).
