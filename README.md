# Ticketing System 

A RESTful ticketing management system built with Laravel 12. This API enables users to create, track, and manage complaint tickets efficiently, supporting user roles such as user, officer, and admin. This project is a part of the learning material from the following course:
[TickTrack: Ticketing System Dengan Laravel 12 dan Vue Js](https://buildwithangga.com/kelas/ticktrack-ticketing-system-dengan-laravel-12-dan-vue-js?main_leads=browseKelas)

---

## 🔧 Main Features

- 📝 Create complaint tickets by users
- 🔍 Track ticket status (in progress, completed, rejected, etc.)
- 👨‍💼 Dashboard API for officers & admins
- 🗂️ Ticket categories and priorities
- 🔐 Authentication and authorization (role-based access)
- 💬 Ticket replies
- 📊 Ticket statistics for admin

---

## 🚀 Technology Stack

- **Framework**: Laravel 12
- **Database**: MySQL
- **Authentication**: Sanctum 
- **Response Format**: JSON API

---

## 📦 Installation

1. **Clone this repository**

2. **Install dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Copy environment file**
   ```bash
   cp .env.example .env
   ```

4. **Generate application key**
   ```bash
   php artisan key:generate
   ```

5. **Configure database**  
   Edit the `.env` file and adjust your database configuration.

6. **Run migrations and seeders**
   ```bash
   php artisan migrate --seed
   ```

7. **Start the server**
   ```bash
   php artisan serve
   ```

---

## 🔑 Main Endpoints

- `POST /api/login` — User login
- `POST /api/register` — User registration
- `GET /api/me` — User profile (auth)
- `POST /api/logout` — Logout (auth)
- `GET /api/ticket` — List tickets (auth)
- `GET /api/ticket/{code}` — Ticket details (auth)
- `POST /api/ticket` — Create new ticket (auth)
- `POST /api/ticket-reply/{code}` — Reply to ticket (auth)
- `GET /api/dashboard` — Dashboard statistics (admin)

---