

## HTML

GET / StaticPagesController#root - shows a page with a hero background image and a search bar to find spots.

**Spots**

- GET /api/users/:user_id/spots - returns booked spots for a given user.

- GET /api/spots - returns spots based on map filters passed through params

**Bookings**

- POST /api/bookings/:booking_id - creates a new booking for a user

- POST /api/bookings/:booking_id - deletes a booking for a user

**Reviews**

- GET /api/reviews/:spot_id - returns all reviews for a single spot

- POST /api/reviews/:spot_id - create a review for a single spot

- POST /api/reviews/:spot_id - edit a review 

- POST /api/reviews/:spot_id - delete a review

**User**

- POST /api/users - sign up

**Session**

- POST /api/session - log in

- DELETE /api/session - log out




 