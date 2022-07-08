## HTML
- `GET / ` - `StaticPagesController#root`

## API Endpoint
### `Users`
- `GET` `/api/users` - returns the users info and the listings and bookings.
- `POST` `/api/users` - sign up
### `Session`
- `POST` `/api/sesison` - log in
- `DELETE` `/api/session` - log out

### `Bookings`
- `GET` `/api/bookings/:userId` - returns the user's bookings
- `GET` `/api/bookings/:id` - returns a specific booking
- `POST` `/api/bookings` - creates a booking
- `PATCH` `/api/bookings/edit` - returns booking form for edit.
- `DELETE` `/api/bookings/:id` - removes a booking

### `Listings`
- `GET` `/api/listings` - returns all listings
- `GET` `/api/listings/:id` - returns a specific listing

### `Reviews`
- `GET` `/api/listings/:listingId/reviews` - returns all reviews for a listing
- `POST` `/api/listings/:listingId/reviews/new` - creates a review for a listing
- `PATCH` `/api/listings/:listingId/reviews/edit` - returns review form for edit
- `DELETE` `/api/reviews/:review:id` - deletes a review


 
