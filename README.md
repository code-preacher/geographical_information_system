# Geographical Information System

Stores and retrieves information about places, with map images, coordinates and distances.

## Features

- Users register and look up places
- Admins manage geo-data, maps and users

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/geographical_information_system.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here_1.zip`, `extract_here_2.zip`, `admin/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `gis` and import `sql/gis.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `config.php`.
6. Start Apache and MySQL, then open `http://localhost/geographical_information_system/`.

## Database tables

`admin_login`, `geodata`, `map`, `user_login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `sql/` | Database file |
| `user/` | User pages |
