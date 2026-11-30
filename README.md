# Hotel Booking Application

## Requirements
- Node.js 18+
- XAMPP with MySQL running
- Modern browser

## Installation
1. Open this folder in VS Code.
2. Run `npm install`.
3. Start XAMPP and open phpMyAdmin.
4. Import `database/hotel_booking_db.sql`.
5. For an existing installation, run `database/migrate_peso_currency.sql` once to apply the Philippine Peso room rates to existing rooms, bookings, and payments.
6. If MySQL credentials differ, set environment variables in PowerShell:
   `set DB_HOST=localhost; set DB_USER=root; set DB_PASSWORD=; set DB_NAME=hotel_booking_db`
7. Run `npm start`.
8. Visit `http://localhost:3000`.

## Accounts
- Register a normal customer account through the Sign Up page.
- Create an admin account by inserting a bcrypt-hashed password for `admin@hotel.com`, or registering an account and changing `role` to `admin` in phpMyAdmin.
- The SQL seed includes the admin account `admin@hotel.com` with password `Admin123!`.
