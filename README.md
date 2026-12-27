# Hotel Room Booking System (MySQL 8.0)

## Project Overview
I built this Hotel Room Booking System database in MySQL 8.0 to handle the core day-to-day data of a hotel—rooms, guests, bookings, payments, extra services, staff, and reviews. Instead of keeping everything in one messy table, the data is split into 8 connected tables with primary and foreign keys so records stay accurate and easy to query.

## Features
- 8 connected tables covering hotels, rooms, guests, bookings, payments, services, staff, and reviews
- Proper primary key and foreign key relationships so bookings, payments, and reviews always link to real records
- Sample data included for all tables so you can test queries right away
- About 30 SQL queries covering basic filtering, `GROUP BY`, `LIMIT`, `INNER JOIN`, and `LEFT JOIN` 

## Tech Stack
- **Database:** MySQL 8.0
- **Tool:** MySQL 8.0 Command Line Client

## Setup & Run Commands
1. Open the MySQL 8.0 Command Line Client and sign in with your password.
2. Create and select the database:
   ```sql
  CREATE DATABASE hotel_booking_system;
  USE hotel_booking_system;
