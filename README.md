# Laravel Blog CMS

A Laravel blog and content-management system with a public blog, category and post pages, authentication, and an authenticated admin area for managing posts and comments.

## Overview

The project separates public reading and account workflows from the authenticated administration area.

## User Roles

- **Admin / authenticated administrator:** Accesses the `/admin` dashboard and post/comment resource management behind Laravel's `auth` middleware.
- **User / registered reader:** Can register and sign in, browse posts, and participate in comment workflows. The current routes do not show a distinct role-based authorization policy beyond authentication.

## Key Features

- Public homepage with published posts
- Category listings and individual post pages
- About and contact pages with validated contact form
- User registration, login, and logout
- Post and comment workflows
- Authenticated admin dashboard and resource routes
- Post metadata: title, slug, excerpt, content, status, publication date, categories, and tags

## Tech Stack

- PHP, Laravel, Eloquent ORM
- Blade templates and database migrations
- MySQL-compatible database
- Vite / frontend assets

## Local Setup

1. Install PHP, Composer, Node.js/npm, and configure a database.
2. Install dependencies:

   ```bash
   composer install
   npm install
   ```

3. Copy `.env.example` to `.env`, configure the database, and generate the application key:

   ```bash
   php artisan key:generate
   ```

4. Create the database and load migrations and seed data:

   ```bash
   php artisan migrate --seed
   ```

5. Build assets and start the app:

   ```bash
   npm run build
   php artisan serve
   ```

On Windows PowerShell, use `Copy-Item .env.example .env`. Open the local URL printed by Artisan.

## What I Learned

- Structuring a Laravel application with public, authentication, and admin routes
- Modeling blog content and related categories, tags, and comments
- Using middleware to protect administrative routes
- Building CRUD workflows and validating user-submitted content
- Managing database setup and frontend assets for local development

## Security Notes

The admin routes use Laravel authentication middleware; this README does not claim additional role authorization that is not evident in the route configuration. The contact form currently logs validated contact details, so review production logging and privacy requirements before deployment. Never commit `.env` or credentials.
