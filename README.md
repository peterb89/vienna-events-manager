# Vienna Event Manager - Professional Portfolio Project

A high-performance, full-stack web application designed for managing and discovering global events in Vienna. This project demonstrates advanced backend logic using Symfony, coupled with a modern, high-contrast user interface.

## 🚀 Key Features

- **Full CRUD System:** Complete management of events (Create, Read, Update, Delete).
- **Dynamic Category Filtering:** Real-time filtering logic based on event types (Music, Art, Sport, Theater, Movie).
- **Intelligent Content Logic:** Custom-built Twig logic to handle different display formats for fixed event dates vs. museum opening hours.
- **Premium Design:** A responsive, "Dark Mode" aesthetic built with Bootstrap 5, featuring high-contrast red accents for a professional look.
- **Data Security:** Robust backend validation and CSRF protection for all form submissions.

## 🛠 Tech Stack

- **Backend:** PHP 8.2 & Symfony Framework
- **Database:** MySQL 8.0 (Doctrine ORM)
- **Frontend:** Twig Template Engine & Bootstrap 5
- **Architecture:** MVC (Model-View-Controller)
- **Tools:** Symfony CLI, Composer, Git, GitHub

## 📂 Database Schema

The project includes a structured MySQL database. The schema handles 12+ data fields per event, including capacity tracking and contact management.
A full database export is available in the root directory: `/vienna_events.sql`.

## ⚙️ Installation & Setup

1. Clone the repository: `git clone https://github.com/peterb89/vienna-events-manager.git`
2. Install dependencies: `composer install`
3. Configure your environment variables in `.env`
4. Run migrations: `php bin/console doctrine:migrations:migrate`
5. Start the server: `symfony serve`
