# Books Script with Login

A small **book management** web app written in plain PHP with MySQL. Users sign up and log in, then add new books and browse the full collection from a control page.

## Features

- **Authentication** — sign up (`sign_up.php` + `sign_up_process.php`) and log in (`log_in_process.php`) with session-based access.
- **Add books** — authenticated users can add a new book (`add_new.php`).
- **Browse books** — view all books (`show_all.php`) from the control page (`control.php`).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP (page-based) |
| Database | MySQL — schema in `booksscript.sql`, connection in `connect.php` |
| Frontend | HTML, CSS, JavaScript |

## Project structure

```
index.php            Landing / login page
sign_up.php          Registration form
sign_up_process.php  Registration handler
log_in_process.php   Login handler
control.php          Control page after login
add_new.php          Add a new book
show_all.php         List all books
connect.php          Database connection
booksscript.sql      Database schema/dump
css/ js/ fonts/      Front-end assets
```

## Getting started

### Requirements

- PHP with a web server (Apache/XAMPP/WAMP) or PHP's built-in server
- MySQL

### Installation

```bash
git clone https://github.com/mohamedelfert/booksScriptWithLogin.git
cd booksScriptWithLogin
```

1. Create a MySQL database and import `booksscript.sql`.
2. Update the database credentials in `connect.php`.
3. Serve the project folder with your web server, or run:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000`, create an account, and start adding books.
