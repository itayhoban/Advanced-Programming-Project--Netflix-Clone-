# Netflix Clone

A full-stack streaming style web app built as the Advanced Programming course project at Bar-Ilan University. It combines a React web client, a Node.js and Express API backed by MongoDB, and a separate C++ TCP recommendation server, plus an Android client. The interesting part is the split: the web tier owns users and content, while recommendations are computed by a multithreaded native server over sockets.

## Features

- Sign up and login with JWT authentication, guest browsing without edit rights, and an admin role for managing movies and categories.
- Movies and categories with full CRUD, search by title, comments, and a personal page per user.
- Recommendations: when a signed in user watches a movie, the Node server sends the user and movie IDs to the C++ TCP server, which returns recommended movies. If fewer than 20 come back, the API fills the list with the most viewed titles.
- Data persists in MongoDB, so users and movies survive restarts.
- Android client with the same core flows: sign in, browse, watch, search.

## Tech Stack

- Web client: React
- API server: Node.js, Express, MongoDB, JWT
- Recommendation server: C++ over TCP sockets, one thread per client connection
- Mobile: Android (Java)
- Docker Compose setup for the web stack

## Architecture

```text
React client  ->  Node.js / Express API  ->  MongoDB
                        |
                        +-- TCP socket -->  C++ recommendation server
Android client ->  Node.js / Express API
```

The main socket in the C++ server accepts connections and hands each one to a new socket handled on its own thread, so several users can get recommendations at the same time without blocking each other.

## API Overview

- Users: GET /users/:id, POST /users, PUT /users/:id
- Tokens: POST /tokens, returns a JWT for a registered user
- Movies: GET /movies/all, POST /movies, GET /movies/:id, PUT /movies/:id, DELETE /movies/:id
- Categories: GET /categories, POST /categories, PUT /categories/:id, DELETE /categories/:id

## Running Locally

With Docker, from the project root:

```bash
docker-compose build
docker-compose up
```

Then open http://localhost:3000. Note: to get admin rights in the Docker setup, set the isAdmin field of your user to true in the container database.

Manually, you need MongoDB running locally with a database named Netflix_database, then:

```bash
cd server && npm install && npm start
cd ../frontend && npm install && npm start
```

The C++ recommendation server builds with g++ and links Winsock on Windows:

```bash
cd cpp_server
g++ src/ConsoleMenu.cpp src/DisplayRecommendedMoviesCommand.cpp src/AddMovieCommand.cpp src/HelpCommand.cpp src/DeleteCommand.cpp src/Utils.cpp -o output.exe -lws2_32
./output.exe
```

## What I Learned

This project is where client-server architecture stopped being theory for me: designing a REST API, protecting it with JWT, keeping three codebases in agreement on one contract, and debugging a native socket server that several clients hit at once. The recommendation flow also taught me to design for partial results, filling gaps gracefully instead of failing the page.

## Author

Itay Hoban, B.Sc. Computer Science, Bar-Ilan University (2026). GitHub: https://github.com/itayhoban

Portfolio: https://muse.ai/s/portfolio-te6xjfxnwm3rxz/dhUL9T3Ulbj8ZJw1utGBcOKAR01xxrSFkW3egKpcONk
