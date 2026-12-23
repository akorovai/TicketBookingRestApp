# Ticket Booking API

[![CI](https://github.com/akorovai/TicketBookingRestApp/actions/workflows/ci.yml/badge.svg)](https://github.com/akorovai/TicketBookingRestApp/actions/workflows/ci.yml)

A REST API for booking cinema tickets. It lists screenings, shows the free seats and creates reservations.

**Stack:** Java 21 · Spring Boot 3.1 · Spring Data JPA · H2 · Lombok

## Booking rules

- A reservation needs a name, a surname and at least one seat.
- Seats can't be booked less than 15 minutes before the screening.
- A seat can be booked only once for the same screening.
- The API calculates the total from the ticket types and saves an expiry time 30 minutes ahead.

| Ticket | Price |
|---|---|
| `ADULT` | 25.00 |
| `STUDENT` | 18.00 |
| `CHILD` | 12.50 |

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/cinema/dates` | Start times of all screenings |
| `GET` | `/cinema/movies` | Movies in a time interval (`startTime` and `endTime` in the request body) |
| `GET` | `/cinema/screening/{id}` | Movie, room and free seats of a screening |
| `GET` | `/cinema/screening/{id}/seats` | Free seats only |
| `PUT` | `/cinema/screening/reservation/{id}` | Book seats for a screening |
| `GET` | `/cinema/screening/reservation/{id}` | Reservation details, by reservation ID |

Booking example:

```json
{
  "name": "John",
  "surname": "Doe",
  "tickets": [
    { "seatId": 1, "ticketType": "ADULT" },
    { "seatId": 2, "ticketType": "CHILD" }
  ]
}
```

## Quick start

You need JDK 21 and Maven.

```bash
git clone https://github.com/akorovai/TicketBookingRestApp.git
cd TicketBookingRestApp
mvn spring-boot:run
```

The API runs at `http://localhost:8080`. The app creates a local H2 database in `data/` and loads sample data from `data.sql` on every start.
