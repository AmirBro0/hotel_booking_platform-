# Hotel Booking Platform

Semester project for Advanced Databases (NoSQL), group SE-2519.

Team: Amir Romanov, Bakytzhan Orazbai.

## Assignment 3: data model

- `docs/a3/` contains the ERD and the CRD as images and as editable draw.io files.
- `data/samples/` contains one sample document per collection in MongoDB Extended JSON.

Collections: `hotels`, `rooms`, `room_inventory`, `guests`, `bookings`, `reviews`.

Import a sample document:

```
mongoimport --db hotel_booking --collection hotels --file data/samples/hotels.json
```
