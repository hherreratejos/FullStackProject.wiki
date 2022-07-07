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
- `GET` `/api/bookings/:userid` - returns the user's bookings
- `GET` `/api/booking/:id` - returns a specific booking
- `POST` `/api/booking` - creates a booking
- `DELETE` `/api/bookings/:id` - removes a booking

### `Listings`
- `GET` `/api/listings/:userid` - returns the user's listings
- `GET` `/api/listing/:id` - returns a specific listing
- `POST` `/api/listing` - creates a listing
- `DELETE` `/api/listings/:id` - removes a listing
 
