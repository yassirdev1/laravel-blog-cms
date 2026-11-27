# Laravel Blog CMS

A Laravel blog and content-management application with a public-facing blog, category and post pages, authentication, and an authenticated admin area for managing posts and comments.

## Features
- Public homepage listing published posts, ordered by publication date
- Category pages and individual published-post pages
- About and contact pages with server-side contact-form validation
- Post listing, detail, editing, deletion, and comment workflows
- User registration, login, and logout routes
- Authenticated admin dashboard with resource routes for posts and comments
- Post metadata including title, slug, excerpt, content, status, publication date, categories, and tags

## Tech stack
- PHP and Laravel
- Eloquent ORM and database migrations
- Blade templates
- MySQL-compatible database configuration
- Vite / frontend assets

## Local setup
1. Install PHP, Composer, Node.js/npm, and configure a database.
2. Install dependencies:

   ~~~bash
   composer install
   npm install
   ~~~

3. Copy .env.example to .env, configure the database, and generate the application key:

   ~~~bash
   php artisan key:generate
   ~~~

4. Create the database and run migrations; then build assets and launch:

   ~~~bash
   php artisan migrate
   npm run build
   php artisan serve
   ~~~

On Windows PowerShell, use Copy-Item .env.example .env. Open the local URL printed by Artisan.

## Main routes
- / — public blog home
- /categories/{category} — category listing
- /posts/{id} — published post
- /about, /contact — informational and contact pages
- /login, /register, /logout — authentication
- /admin — authenticated admin dashboard
- /admin/posts, /admin/comments — admin resource routes

## Security and local configuration
The repository ignores .env, dependencies, and local MySQL diagnostic scripts. Do not commit credentials or local environment files. The contact form currently logs validated contact details; review production logging and privacy requirements before deployment.
