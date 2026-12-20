# EventHive Database & SQL Queries

PostgreSQL database design and reporting queries for EventHive, an event management and ticket booking system.

## Project Overview

EventHive is a platform where organizers can create events and users can book tickets. I built this PostgreSQL database setup with 3 tables (`users`, `events`, `bookings`) to handle seat counts, ticket prices, cancellations and run 4 SQL reports like finding events with no bookings and checking total revenue.

## Design Considerations

While designing the database I tried to follow all the business rules properly:

- Kept 3 separate tables (`users`, `events`, `bookings`) so user info, event details and booking records stay clean.
- User `role` can be `attendee` or `organizer`, default is `attendee`. Both can book tickets, just organizers cant book their own event.
- Two different events can have the same `title`, so `title` is not unique.
- `total_seats` must be greater than 0. When a new event is added, `available_seats` starts equal to `total_seats` and always stays between 0 and `total_seats`.
- Used `NUMERIC(10, 2)` for `price` and `total_price` so money stays in 2 decimal places and cannot be negative.
- Saved `total_price` (`tickets_booked * price`) inside `bookings` at booking time, so if an organizer updates the event price later it wont mess up old bookings.
- When a booking is cancelled, we restore the seats back to `available_seats` and change `status` to `cancelled` instead of deleting the row, so booking history is still there.
- Used `CHECK` constraints for `role` and `status` instead of enum, and added `created_at` and `updated_at` timestamps on all tables (`updated_at` updates whenever a row changes).

## Table Details

### 1. `users`
Stores user accounts for both attendees and organizers.

- `id`: `INTEGER` (Primary Key, auto generated)
- `name`: `VARCHAR(255)` (required)
- `email`: `VARCHAR(255)` (required, unique)
- `password`: `VARCHAR(255)` (required, hashed password)
- `role`: `VARCHAR(20)` (required, default `'attendee'`, only `'attendee'` or `'organizer'`)
- `created_at`: `TIMESTAMPTZ` (required, auto set)
- `updated_at`: `TIMESTAMPTZ` (required, updates on change)

### 2. `events`
Stores all events created by organizers.

- `id`: `INTEGER` (Primary Key, auto generated)
- `title`: `VARCHAR(255)` (required)
- `description`: `TEXT` (required)
- `category`: `VARCHAR(100)` (required)
- `date`: `TIMESTAMPTZ` (required, event date and time)
- `location`: `VARCHAR(255)` (required)
- `total_seats`: `INTEGER` (required, must be `> 0`)
- `available_seats`: `INTEGER` (required, between `0` and `total_seats`)
- `price`: `NUMERIC(10, 2)` (required, `>= 0`)
- `organizer_id`: `INTEGER` (required, Foreign Key to `users.id`)
- `created_at`: `TIMESTAMPTZ` (required, auto set)
- `updated_at`: `TIMESTAMPTZ` (required, updates on change)

### 3. `bookings`
Stores ticket bookings made by users.

- `id`: `INTEGER` (Primary Key, auto generated)
- `event_id`: `INTEGER` (required, Foreign Key to `events.id`)
- `attendee_id`: `INTEGER` (required, Foreign Key to `users.id`)
- `tickets_booked`: `INTEGER` (required, `>= 1`)
- `total_price`: `NUMERIC(10, 2)` (required, `>= 0`)
- `status`: `VARCHAR(20)` (required, default `'confirmed'`, only `'confirmed'` or `'cancelled'`)
- `created_at`: `TIMESTAMPTZ` (required, auto set)
- `updated_at`: `TIMESTAMPTZ` (required, updates on change)

## Table Relationships

- **User -> Events (1:N / N:1):** One organizer can create zero or many events, and each event has one organizer (`events.organizer_id`).
- **User -> Bookings (1:N / N:1):** One user can make zero or many bookings, and each booking belongs to one user (`bookings.attendee_id`).
- **Event -> Bookings (1:N / N:1):** One event can get zero or many bookings, and each booking is for one event (`bookings.event_id`).
- **Attendance (M:N):** Many users can attend many events and one event can have many attendees. I showed this M:N relation through the `bookings` table using the last two 1:N relationships, keeping the organizer relation separate.

## ERD

- **Lucidchart Diagram:** https://lucid.app/lucidchart/781b6bab-0439-48fd-a117-8c89d41a7efa/view

## Query Explanations

All 4 queries are in `queries.sql` and I tested them in PostgreSQL with the sample dataset (5 users, 7 events, 15 bookings).

- **Query 1 (Booking history):** Used `INNER JOIN` on `bookings`, `users`, and `events` to get booking id, attendee name, event id, event title, tickets booked, total price and status. Didn't filter out `cancelled` because we need full history, and sorted by `b.id ASC`.
- **Query 2 (Events with no booking history):** Used `WHERE NOT EXISTS` to check if any row in `bookings` matches `e.id`. Did not check `status` inside the subquery, because if an event only has cancelled bookings it still has booking history. Sorted by `e.id ASC`.
- **Query 3 (Available tech events):** Used `WHERE` and `AND` to find events where `category = 'tech'`, `available_seats > 0`, and `date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'`. Used `+06` directly in the timestamp so the Dhaka cutoff works no matter what timezone or day I run it. Sorted by `e.date ASC, e.id ASC`.
- **Query 4 (Ticket sales and revenue):** Joined `events` and `bookings`, filtered `b.status = 'confirmed'` with `WHERE` before grouping so cancelled bookings dont get counted. Grouped by `e.id, e.title` so two events with the same title stay separate, used `HAVING COUNT(b.id) > 2` to only show events with more than 2 confirmed bookings, and sorted by `revenue DESC, e.id ASC`.

## Viva Video

- **Video Link:** 

1. Primary keys : https://drive.google.com/file/d/1xQnGoURHtSRbETP6Qx9YM_VKO0elursU/view?usp=sharing
2. Foreign keys : https://drive.google.com/file/d/1pgCc-CVmYbxDQxj8i8oeY4wNqI3UiVjm/view?usp=sharing
3. Filtering : https://drive.google.com/file/d/1KaqipHkrxECnZHKbFyMRDZ2g4xl2ljzE/view?usp=sharing
4. Joins : https://drive.google.com/file/d/1N_BOuo9w9diIUYcmQ2DFpK8NxiTnbC4T/view?usp=sharing

## Conclusion

From this assignment I learned how to map real business rules into PostgreSQL tables with proper keys and `CHECK` constraints, how a middle table like `bookings` handles M:N relationships, and the practical difference between filtering rows with `WHERE` vs filtering grouped results with `HAVING`.
