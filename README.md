<img src=".github/cover.svg" alt="University canteen online: menu, cart, voucher and invoice" width="100%">

# University canteen, online

A web app where students, faculty and staff order canteen food ahead and pick it up. Built by a team for the Web Technologies course at AIUB.

## What it does

**For everyone**

- Browse the menu, search for dishes and filter by canteen
- Fill a cart, apply a voucher code and get an invoice with a pickup time
- Register, edit a profile, and reset a forgotten password with a code sent by email

**For canteen staff**

- Add, edit and remove menu items and daily specials
- Create and remove vouchers
- See every order in one place

## Built with

PHP, MySQL, JavaScript with jQuery, HTML and CSS. Email goes through PHPMailer, and checkout is wired to the SSLCommerz test gateway.

## Run it

1. Put the project in the web folder of a PHP and MySQL server such as XAMPP.
2. Create a database named `university_canteen` with the tables `users`, `food_items`, `special_items`, `vouchers` and `invoice`. The repository has no SQL export, so the columns have to be read from the PHP files.
3. Run `composer install`.
4. Set `MAIL_USERNAME` and `MAIL_PASSWORD` as environment variables to turn on password reset emails.
5. Open `home.php`.

## Team

This is a fork of [HasibXSarkar/WebTech_Project](https://github.com/HasibXSarkar/WebTech_Project), the team's shared repository.
