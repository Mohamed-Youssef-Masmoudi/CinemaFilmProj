# 🎬 Cinema CRUD (Symfony)

A simple Symfony application to manage a cinema: movies, rooms, and screenings (create, read, update, delete).

## Features

- Add, view, edit, and delete movies
- Manage cinema rooms
- Manage screenings (movie, room, date and time)
- Simple Twig interface

## Tech Stack

- PHP 8.2+
- Symfony 7
- Doctrine ORM
- MySQL / PostgreSQL / SQLite
- Twig
- Composer

## Requirements

- PHP 8.2 or higher
- Composer
- Symfony CLI (optional but recommended)
- A database (MySQL, PostgreSQL, or SQLite)

## Installation

```bash
# 1. Clone the project
git clone https://github.com/your-username/cinema-crud.git
cd cinema-crud

# 2. Install dependencies
composer install
```

## Configuration

Edit the `.env` file (or create `.env.local`) and set your database:

```env
DATABASE_URL="mysql://root:password@127.0.0.1:3306/cinema?serverVersion=8.0"
```

## Database Setup

```bash
# Create the database
php bin/console doctrine:database:create

# Run migrations
php bin/console doctrine:migrations:migrate
```

## Run the Application

```bash
symfony server:start
```

Or without the Symfony CLI:

```bash
php -S localhost:8000 -t public
```

Open **http://localhost:8000** in your browser.

## Project Structure

```
cinema-crud/
├── src/
│   ├── Controller/    # MovieController, RoomController, ...
│   ├── Entity/        # Movie, Room, Screening
│   ├── Form/          # Form types
│   └── Repository/    # Doctrine repositories
├── templates/         # Twig templates
│   └── movie/         # index, show, new, edit
├── migrations/        # Database migrations
├── public/            # Entry point (index.php)
└── .env
```

## Entities

**Movie**
| Field       | Type     |
|-------------|----------|
| id          | integer  |
| title       | string   |
| description | text     |
| duration    | integer (minutes) |
| releaseDate | date     |

**Room**
| Field    | Type    |
|----------|---------|
| id       | integer |
| name     | string  |
| capacity | integer |

**Screening**
| Field     | Type     |
|-----------|----------|
| id        | integer  |
| movie     | Movie    |
| room      | Room     |
| startTime | datetime |
| price     | float    |

## Routes

| Method | URL                  | Action          |
|--------|----------------------|-----------------|
| GET    | `/movie`             | List movies     |
| GET    | `/movie/new`         | Create form     |
| POST   | `/movie/new`         | Save new movie  |
| GET    | `/movie/{id}`        | Show a movie    |
| GET    | `/movie/{id}/edit`   | Edit form       |
| POST   | `/movie/{id}/edit`   | Update movie    |
| POST   | `/movie/{id}`        | Delete movie    |

The same pattern applies to `/room` and `/screening`.

## Useful Commands

```bash
# Generate an entity
php bin/console make:entity Movie

# Generate a CRUD (controller, form, templates)
php bin/console make:crud Movie

# Create a migration after changing entities
php bin/console make:migration
php bin/console doctrine:migrations:migrate

# Clear cache
php bin/console cache:clear
```

## Tests

```bash
php bin/phpunit
```

## License

MIT
