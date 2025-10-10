# Odin Kittens API

A Ruby on Rails application for managing adorable kittens with both web interface and JSON API support.

## Description

This project is part of The Odin Project's Ruby on Rails curriculum. It demonstrates building a full CRUD (Create, Read, Update, Delete) application with RESTful routing and API capabilities.

## Features

- Complete web interface for managing kittens
- RESTful JSON API for programmatic access
- Kitten attributes: name, age, cuteness, and softness
- Full CRUD operations (Create, Read, Update, Delete)
- Flash messages for user feedback
- Form validation and error handling

## Getting Started

### Prerequisites

- Ruby (version specified in .ruby-version)
- Rails
- SQLite3

### Installation

1. Clone the repository
2. Install dependencies:

   ```bash
   bundle install
   ```

3. Set up the database:

   ```bash
   rails db:create
   rails db:migrate
   ```

4. Start the server:

   ```bash
   rails server
   ```

5. Visit `http://localhost:3000` in your browser

## API Usage

The application responds to JSON requests. You can interact with the API using tools like `rest-client` or `curl`.

### Examples

Get all kittens:

```bash
curl http://localhost:3000/kittens.json
```

Get a specific kitten:

```bash
curl http://localhost:3000/kittens/1.json
```

## Project Link

[The Odin Project - Kittens API](https://www.theodinproject.com/lessons/ruby-on-rails-kittens-api)
