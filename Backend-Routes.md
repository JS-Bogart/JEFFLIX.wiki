# Backend Routes

## API Endpoints
### Users
* GET /api/users - Returns user information
* POST /api/users - Create account
### Session
* POST /api/session - Sign in
* DELETE /api/session - Sign out
### Movies
* GET /api/movies - Get movie information to display on page
### Actors
* GET /api/actors - Get actor names to display on movies
### Genres
* GET /api/genres - Get genres to display on movies
### Castings
* GET /api/actors - Get actor names to display on movies
### Movie-Genres
* GET /api/genres - Get genres to display on movies
### MyList
* GET /api/my_list - Displays a user's list
* POST /api/my_list/ - Add film to list
* DELETE /api/my_list/:movie_id - Remove film from list