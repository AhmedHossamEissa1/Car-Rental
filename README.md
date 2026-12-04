# 🚗 Car Rental System

**A full-stack web application that manages a car rental business: customers search for and reserve cars online, and admins manage the fleet and pull reports.**

Built as a team project with **PHP**, **MySQL**, and vanilla **HTML / CSS / JavaScript**.

<p align="center">
  <img src="screenshots/1.png" width="280" alt="Screenshot 1" />
  <img src="screenshots/2.png" width="280" alt="Screenshot 2" />
  <img src="screenshots/3.png" width="280" alt="Screenshot 3" />
</p>

---

## The problem

Rental offices often track cars, reservations, pick-ups and payments by hand. That is slow, easy to get wrong, and hard to run across several office locations.

This system moves the whole flow online: customers can browse and reserve a car from anywhere, and staff get an admin panel for fleet management and reports.

## Features

### Customers
- **Sign up and log in** (separate User / Admin login)
- **Home page** with a selection of available cars
- **Car details page** with year, price per day, color, seats and the pick-up office
- **Two search modes:**
  - *Quick search* by a single value (model, year, plate ID, status or price)
  - *Advanced search* by year, model, price range, country and state
- **Reservation and payment**
  - Choose pick-up and return dates
  - **Availability check**: overlapping reservations are rejected and the existing booking dates are shown
  - Out-of-service cars cannot be reserved
  - Live price estimate (days × price per day)
  - **Pay now** (card) or **pay at pick-up** (cash)

### Admin panel
- **Add a new car** (model, year, plate ID, price, color, seats, image, office, status)
- **Update car status**: `Available`, `out of service` or `rented`
- **Reports:**
  1. All reservations, with full car and customer information, in a period
  2. All reservations, with car information, in a period
  3. Status of every car on a specific day
  4. All reservations of a specific customer
  5. Daily payments within a period

### Multiple offices
Cars belong to an office (country / state), so the same system serves several locations.

## Tech stack

| Layer | Technology |
|---|---|
| Back end | **PHP** (sessions, `mysqli`, small `user` / `admin` classes) |
| Database | **MySQL** |
| Front end | HTML5, CSS3, vanilla JavaScript (form validation and price calculation) |
| Local server | XAMPP / WAMP / Laragon |

## Database design

An ER diagram is available in [`database/Untitled Diagram.drawio.pdf`](database/Untitled%20Diagram.drawio.pdf).

| Table | Purpose |
|---|---|
| `office` / `office_phone` | Rental locations and their phone numbers |
| `car` | Fleet: model, year, plate, price per day, color, seats, status, image, office |
| `user` / `user_phone` | Customer accounts and phone numbers |
| `admin` | Staff accounts |
| `reservation` | Links a customer, a car, an office and an admin, with reservation / pick-up / return dates |
| `payment` | Payment status (`cash` or `visa`), remaining amount and date for each reservation |

## Project structure

```
Car-Rental/
├── index.php            # Login page (user / admin)
├── signup.php           # Customer registration
├── home.php             # Customer home: available cars
├── findcar.php          # Quick and advanced search forms
├── car_details.php      # Single car page
├── payment.php          # Dates, availability check, payment, reservation
├── class.php            # user and admin classes (login, signup, queries)
├── config.php           # Database connection settings
├── backend/
│   ├── admin.php        # Admin panel: reports, add car, update status
│   └── finalsearch.php  # Search results
├── database/            # SQL schema, demo data and ER diagram
├── css/  javascript/  assets/
└── screenshots/
```

## Getting started

**Prerequisites:** PHP 7.4+ and MySQL (for example through [XAMPP](https://www.apachefriends.org/)).

```bash
git clone https://github.com/AhmedHossamEissa1/Car-Rental.git
```

1. Copy the project folder into your server root (`htdocs` in XAMPP) and start **Apache** and **MySQL**.
2. Open **phpMyAdmin** (or the MySQL CLI) and import, in this order:
   - `database/schema.sql`, which creates the `car_rental` database and tables
   - `database/seed.sql`, which adds demo offices, cars, users and reservations
3. The app connects with the default local settings (`root`, empty password, database `car_rental`). If yours are different, update `config.php`. A few pages open their own connection, so search the project for `new mysqli(` and `mysqli_connect(` and update those too.
4. Open `http://localhost/Car-Rental/` in your browser.

**Demo accounts** (from `seed.sql`)

| Role | Email | Password |
|---|---|---|
| Customer | `demo@example.com` | `demo123` |
| Admin | `admin@example.com` | `admin123` |

## Known limitations and next steps

This was built as a learning project, and these are the improvements I would make next:

- [ ] Use **prepared statements** instead of building SQL with string concatenation
- [ ] Hash passwords with `password_hash()` / `password_verify()` instead of MD5
- [ ] Stop script execution after every redirect (`exit`) and enforce **role-based access** for admin pages
- [ ] Read database credentials from a single config file or environment variables
- [ ] Replace the demo payment form with a real payment gateway integration
- [ ] Add pagination to search results and admin reports

## Team

Built collaboratively by:

- Ahmed Hossam
- Mohamed Emad
- Ali Hassan
- Nour Nafady
