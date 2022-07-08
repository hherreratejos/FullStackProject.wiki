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
- `GET` `/api/listing/:id` - returns a specific listing


 
