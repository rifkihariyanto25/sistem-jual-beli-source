# Digital Product E-commerce

A web application for selling digital products, with an admin panel for managing the catalog and page content. It is built with Laravel and Filament.

## Features

- Home page with popular products, latest products, testimonials, and FAQs
- Product detail page with currently valid vouchers
- Checkout page
- Admin panel for products, categories, orders, payment methods, and site settings

## Tech Stack

- Laravel 12
- PHP 8.2
- Filament 5
- Tailwind CSS 4 and Vite

## Getting Started

Prerequisites: PHP 8.2 or later, Composer, and Node.js.

```bash
git clone https://github.com/rifkihariyanto25/digital-product-ecommerce.git
cd digital-product-ecommerce
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
npm run build
php artisan serve
```

Set the database connection in `.env` before running the migrations.

The admin panel is available at `http://localhost:8000/admin`. The initial account is created by `database/seeders/DatabaseSeeder.php` and should be changed before the application is published.

## License

[MIT License](LICENSE). Copyright (c) 2026 Rifki Aditya Hariyanto. Keep this copyright notice when you copy or reuse the code.
