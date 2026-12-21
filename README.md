# Recording Studio Console App

A Java console application for managing a recording studio catalog of artists, albums, songs, users, and playlists. It uses JDBC with MySQL and separates console views, business services, and database repositories. This project was developed for the Programming (Java) NC III course at Joysis Tech Voc Inc.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Database Requirements](#database-requirements)
- [Use Cases](#use-cases)
- [Getting Started](#getting-started)
- [Running the App](#running-the-app)
- [Sample Usage](#sample-usage)
- [Design Decisions](#design-decisions)
- [Troubleshooting](#troubleshooting)
- [Author](#author)
- [Acknowledgements](#acknowledgements)

## Features

- User registration and login with BCrypt password hashing
- Role-based menus for `USER` and `ADMIN` accounts
- Browse artists, albums, and active songs
- Search active artists, albums, songs, playlists, and users by name or keyword
- Admin CRUD operations for artists, albums, songs, playlists, and users
- Archive and restore artists, albums, songs, playlists, and users; permanent deletion is also available
- User playlist management, including adding and removing songs
- The service layer checks that a user has at most one playlist
- Prepared statements for JDBC queries and try-with-resources for database operations
- Console prompts for invalid input, confirmation before permanent deletion, and Enter-to-keep prompts when updating values

## Tech Stack

| Area | Technology |
| --- | --- |
| Language | Java 21 (configured in Maven) |
| Database | MySQL, accessed through JDBC |
| JDBC driver | MySQL Connector/J 9.7.0 |
| Password hashing | jBCrypt 0.4 |
| Build and dependency management | Maven |
| IDE | IntelliJ IDEA (recommended) |

## Architecture

The application uses a three-tier structure with dependencies flowing from the console view to services to repositories:

```text
Console user
     |
     v
View tier       Reads input and displays menus and results
     |
     v
Service tier    Applies validation and business rules
     |
     v
Repository tier Runs JDBC queries and maps database rows to models
     |
     v
   MySQL
```

The `model` package contains the Java objects shared by the tiers. `App` creates and wires the database connection, repositories, services, and views using constructor injection. SQL is kept in repositories; console input and output are handled by views.

## Project Structure

```text
RecordingStudioApplication/
├── pom.xml
└── src/main/java/com/joysistvi/recordingapp/
    ├── App.java
    ├── config/
    │   └── DbConnection.java
    ├── model/
    │   ├── Album.java
    │   ├── Artist.java
    │   ├── Playlist.java
    │   ├── Song.java
    │   └── User.java
    ├── repository/
    │   ├── AlbumRepository.java
    │   ├── AlbumRepositoryImpl.java
    │   ├── ArtistRepository.java
    │   ├── ArtistRepositoryImpl.java
    │   ├── PlaylistRepository.java
    │   ├── PlaylistRepositoryImpl.java
    │   ├── SongRepository.java
    │   ├── SongRepositoryImpl.java
    │   ├── UserRepository.java
    │   └── UserRepositoryImpl.java
    ├── service/
    │   ├── AlbumService.java
    │   ├── AlbumServiceImpl.java
    │   ├── ArtistService.java
    │   ├── ArtistServiceImpl.java
    │   ├── PlaylistService.java
    │   ├── PlaylistServiceImpl.java
    │   ├── SongService.java
    │   ├── SongServiceImpl.java
    │   ├── UserService.java
    │   └── UserServiceImpl.java
    ├── view/
    │   ├── AlbumView.java
    │   ├── ArtistView.java
    │   ├── PlaylistView.java
    │   ├── SongView.java
    │   └── UserView.java
    └── cliview/                     # Additional console view classes in the source tree
        └── ...
```

`App.java` currently wires the classes in `view`. The separate `cliview` package also exists in the source tree.

## Database Requirements

The application connects to a MySQL database named `studio_db` at `localhost:3306`. The repository does not currently include a database schema or seed-data script, so create the database and tables before running the application.

The JDBC repositories expect these tables and columns:

| Table | Columns used by the application |
| --- | --- |
| `artists` | `id`, `name`, `is_archived` |
| `albums` | `id`, `name`, `year`, `artist_id`, `is_archived` |
| `songs` | `id`, `title`, `genre`, `length`, `album_id`, `is_archived` |
| `users` | `id`, `username`, `password`, `email`, `role`, `is_archived` |
| `playlists` | `id`, `name`, `user_id`, `is_archived` |
| `playlist_songs` | `playlist_id`, `song_id` |

Use integer primary keys for the `id` columns, and foreign keys from `albums.artist_id` to `artists.id`, `songs.album_id` to `albums.id`, `playlists.user_id` to `users.id`, and the join table to `playlists` and `songs`. The application stores song length as text such as `3:45`. User registration sets the role to `USER`; an administrator can promote an account by updating its `role` to `ADMIN`.

The one-playlist-per-user rule is checked by `PlaylistServiceImpl`. The repository does not provide a schema constraint for this rule, so a database `UNIQUE` constraint on `playlists.user_id` is recommended if the database should enforce it as well.

## Use Cases

**All accounts:**

- Register and log in

**USER:**

- Browse artists, albums, and songs
- Search songs
- View and manage their playlist
- Add songs to and remove songs from their playlist

**ADMIN:**

- Manage artists, albums, songs, playlists, and users
- Search catalog entries, playlists, and users
- Archive, restore, and permanently delete records

Self-registration creates a `USER` account. To create an administrator, register an account and then change its role in MySQL:

```sql
UPDATE users SET role = 'ADMIN' WHERE username = 'your_username';
```

## Getting Started

### Prerequisites

- JDK 21
- MySQL Server
- Maven 3.8 or newer, or the Maven wrapper supplied with IntelliJ IDEA
- IntelliJ IDEA (optional, for the recommended run configuration)

### 1. Clone the repository

```bash
git clone https://github.com/siel-dotcom/b526-csp1-ra-ola-cassandramher-.git
cd b526-csp1-ra-ola-cassandramher-
```

### 2. Create the database and tables

Create the `studio_db` database and the tables listed in [Database Requirements](#database-requirements) using MySQL Workbench or the MySQL CLI. No SQL setup script is included in this repository.

### 3. Configure the database connection

Edit `src/main/java/com/joysistvi/recordingapp/config/DbConnection.java` to match your local MySQL credentials:

```java
private final static String URL = "jdbc:mysql://localhost:3306/studio_db";
private final static String USERNAME = "root";
private final static String PASSWORD = "";
```

Set `PASSWORD` to the password for your local MySQL account. Do not commit real database credentials to the repository.

### 4. Build the project

From the project root, compile with Maven:

```bash
mvn clean compile
```

## Running the App

Open the project in IntelliJ IDEA, allow Maven to import the dependencies, then run `src/main/java/com/joysistvi/recordingapp/App.java`. Ensure MySQL is running and the `studio_db` tables exist first.

The Maven project does not currently configure an executable or shaded JAR, so `mvn package` alone does not create the runnable JAR command described in some generic Maven guides. To run outside the IDE, configure a suitable Maven packaging plugin or construct a classpath that includes the runtime dependencies.

## Sample Usage

The console starts with an authentication menu similar to:

```text
=== RECORDING STUDIO APP ===
1. Login
2. Register Account
3. Exit
```

After login, the application displays a user or admin dashboard based on the account's role. Users can browse and search the catalog and manage a playlist. Admins can open the management menus for songs, artists, albums, playlists, and users.

## Design Decisions

- Passwords are hashed with BCrypt before they are stored.
- Records use an `is_archived` flag so they can be hidden from active listings and restored later; permanent deletion is also available.
- JDBC values are bound through prepared statements.
- Services hold validation and application rules, while views handle console interaction and repositories handle SQL.
- Repository and service interfaces separate callers from their concrete implementations.
- Song length is kept as text (for example, `3:45`) for straightforward console entry and display.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `No suitable driver found` | Run through IntelliJ with Maven dependencies imported, or include MySQL Connector/J on the runtime classpath. |
| `Access denied for user` | Check `USERNAME` and `PASSWORD` in `DbConnection.java`. |
| `Unknown database 'studio_db'` | Create the database and tables described above. |
| `Communications link failure` | Confirm MySQL is running and listening on port `3306`. |
| IntelliJ does not clear the console | ANSI clear-screen sequences may not work in every IDE console; use a terminal that supports ANSI escape codes. |
| `mvn` is not recognized | Install Maven or use the Maven wrapper provided by the IDE, and ensure Maven's `bin` directory is on `PATH`. |

## Author

Cassandramher S. Ranola — [@siel-dotcom](https://github.com/siel-dotcom)

## Acknowledgements

- Course instructor: Jareth Ronquillo, Joysis Tech Voc Inc.
- Programming (Java) NC III course
