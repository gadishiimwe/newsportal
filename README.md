# News Portal

A PHP and MySQLi news publishing application with a public-facing site and an administration area. The project includes the original SQL files, bundled editor and interface assets, and pages for managing published content.

## Technologies
- PHP with MySQLi
- SQL (MySQL)
- HTML
- CSS
- JavaScript
- MySQL
- TinyMCE (bundled rich-text editor)

## Features
- Browse, search, and read news articles
- Organize posts with categories and subcategories
- Administration pages for posts, categories, and sub-administrator accounts
- Review and moderate comments
- Contact, about, and site-content pages

## Requirements
- Apache with PHP
- MySQL
- PHP MySQLi extension

XAMPP, WAMP, or an equivalent local PHP/MySQL stack can provide these services.

## Installation
1. Copy the `newsportal/` directory into your web server's document root.
2. Create a MySQL database named `newsportal`.
3. Import [`SQL File/newsportal.sql`](SQL%20File/newsportal.sql) into that database.
4. Configure the database settings in:
   - `newsportal/includes/config.php`
   - `newsportal/admin/includes/config.php`
5. Open `http://localhost/newsportal/` in a browser. The administration area is at `http://localhost/newsportal/admin/`.

The project also includes a SQL dump at `newsportal/newsportal.sql`; both original database files are preserved. Use local development credentials in the configuration files. Do not commit production database credentials or real user data.