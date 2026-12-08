# Bus Reservation System

A C++ console program for managing buses and passenger seat reservations. The project uses a menu-based workflow for bus routes, schedules, fares, and seat allocation.

## What it does

- Records bus details, driver names, routes, times, and fares.
- Reserves passenger seats on configured buses.
- Shows bus availability and displays a ticket with the fare and passenger details in the console.
- Has five bus slots with 32 seat positions each.

## Project file

- `Bus Reservation System.cpp` contains the console application.

## Build it locally

Use a C++ compiler on Windows. The source uses `<conio.h>` and Windows console commands such as `cls` and `color`. It also declares `main()` without a return type. When preparing it for a modern C++ compiler, change that declaration to `int main()` and use the compiler's supported console input function if it rejects `getch()`.

## Try the reservation flow

1. In **Admin**, use **Buses Installation** to enter a bus, route, schedule, and fare. The source uses a fixed demo password for the admin menu.
2. Return to the main menu and choose **Customer**. Select **Seats Reservation** and enter the bus serial number, seat number, and a sample passenger name.
3. Select **Ticket Generation** and enter the same bus and seat numbers to display the ticket.

## Known limitations

- Bus details, reservations, and ticket numbers reset when the program closes. Persistent storage, including SQLite, has yet to be implemented.
- Reservation and ticket lookups use `0` in place of seat `10`, while the seat display shows `10`. Seat numbering and checks for already reserved seats need work before the program can handle reliable bookings.

## Hosting

GitHub can host the source code, but GitHub Pages cannot run a C++ console program.

## License

No license file was included with the project. Confirm ownership before redistributing it.
