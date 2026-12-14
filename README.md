# OpenMusic API

OpenMusic API is a RESTful backend for managing music albums and songs. It is built with JavaScript and Node.js using Hapi, and stores data in a PostgreSQL database through the `pg` package.

## Features

- Create, retrieve, update, and delete albums.
- Create, retrieve, update, and delete songs.
- Retrieve an album together with the songs associated with that album.
- Retrieve all songs or filter songs by title and/or performer.
- Validate request payloads with Joi.
- Generate unique IDs with Nano ID.
- Convert client and server errors into consistent JSON responses.

## Database

The migration creates two PostgreSQL tables:

- `albums`: `id`, `name`, and `year`.
- `musics`: `id`, `title`, `year`, `performer`, `genre`, `duration`, and `album_id`.

The application uses `albumId` in song requests, maps it to `album_id` in the database, and assigns generated IDs in the `album-` or `song-` format.

## API Endpoints

### Albums

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/albums` | Create an album |
| `GET` | `/albums/{id}` | Get an album and its songs |
| `PUT` | `/albums/{id}` | Update an album |
| `DELETE` | `/albums/{id}` | Delete an album |

Album payload:

```json
{
  "name": "Open Album",
  "year": 2026
}
```

### Songs

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/songs` | Create a song |
| `GET` | `/songs` | Get all songs |
| `GET` | `/songs/{id}` | Get a song by ID |
| `PUT` | `/songs/{id}` | Update a song |
| `DELETE` | `/songs/{id}` | Delete a song |

Song payload:

```json
{
  "title": "Open Song",
  "year": 2026,
  "genre": "Rock",
  "performer": "Open Artist",
  "duration": 240,
  "albumId": "album-example"
}
```

`duration` and `albumId` are optional. The song collection supports partial and combined filtering with `title` and `performer` query parameters:

```text
GET /songs?title=open
GET /songs?performer=artist
GET /songs?title=open&performer=artist
```

## Project Structure

- `src/server.js` starts Hapi, enables CORS, registers plugins, and handles response errors.
- `src/api/albums` contains album routes and request handlers.
- `src/api/musics` contains song routes and request handlers.
- `src/services/postgres` executes PostgreSQL queries.
- `src/validator` validates album and song payloads with Joi.
- `src/exceptions` defines custom client, invariant, and not-found errors.
- `migrations` contains PostgreSQL table creation and rollback scripts.

## Setup

Install dependencies:

```bash
npm install
```

Create a `.env` file and configure the Hapi host and port, along with the PostgreSQL connection variables used by `pg`:

```env
HOST=localhost
PORT=5000
PGHOST=localhost
PGPORT=5432
PGDATABASE=openmusic
PGUSER=postgres
PGPASSWORD=your-password
```

Run the database migration:

```bash
npm run migrate up
```

Start the server in development mode:

```bash
npm run start:dev
```

Or start it without Nodemon:

```bash
npm start
```

## Scripts

```bash
npm start             # Start the server
npm run start:dev     # Start with Nodemon
npm run lint          # Lint and fix source files
npm run migrate up    # Apply database migrations
npm run migrate down  # Roll back database migrations
```

## Dependencies

- **Hapi**: HTTP server and API routing
- **PostgreSQL and `pg`**: database storage and SQL queries
- **Joi**: request payload validation
- **Nano ID**: unique album and song IDs
- **dotenv**: environment variable loading
- **node-pg-migrate**: database migrations
- **Nodemon**: development server reloads
