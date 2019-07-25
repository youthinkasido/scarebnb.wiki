

## HTML

GET / StaticPagesController#root - shows a page with a hero background image and a search bar to find spots.

## API Endpoints

 API endpoints refer to the location of an object or objects, in our case, a spot or spots.

**Spots**

GET /api/spots - returns a gallery of all spots with their booking information.

GET /api/spots/:id - returns a single spot with booking information.

**Reviews**

GET /api/reviews/:spot_id - returns all reviews for a single spot

POST /api/reviews/:spot_id - create a review for a single spot

**User**

POST /api/users - sign up

**Session**

POST /api/session - log in

DELETE /api/session - log out




 