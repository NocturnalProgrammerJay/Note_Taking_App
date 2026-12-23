# Note Taking App

A small app that shows beginners how a website talks to its server.

**[Try it, and watch the messages go back and forth](https://jamarandrade.netlify.app/notes)**

![Note Taking App with the FAU Owls logo](https://user-images.githubusercontent.com/96387037/211724370-2e83fb2d-4616-4e1b-9f97-f53f8ea15927.PNG)

## What's inside

| Part | Built with |
|---|---|
| The page | HTML, CSS and JavaScript, in `public` |
| The server | PHP, in `api` and `models` |
| The notes | A MySQL database |

[NOTES.md](NOTES.md) follows one request from the page to the database and back.

## Run it

1. Install XAMPP, which includes PHP, MySQL and phpMyAdmin.
2. Empty the `htdocs` folder inside your XAMPP folder. Move anything you want to keep first.
3. Put this project's files straight into `htdocs`, so `index.php` is at the top.
4. Copy `.env.example` to `.env` and fill in your database details.
5. Start Apache and MySQL in the XAMPP Control Panel, then open http://localhost/.

## About

Yuri and I made this to teach student club members at Florida Atlantic University. You can find Yuri at [yuri-xyz](https://github.com/yuri-xyz).
