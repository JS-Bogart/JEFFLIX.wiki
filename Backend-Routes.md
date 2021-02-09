# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `Users`
* `POST /api/users` - Create account
### Session
* `POST /api/session` - Sign in
* `DELETE /api/session` - Sign out
### `Movies`
* `GET /api/movies` - Get movie information to display on page
### `Genres`
* `GET /api/genres` - Get genres to display on movies
### `MyList`
* `POST /api/my_list/` - Add film to list
* `DELETE /api/my_list/:id` - Remove film from list
### `Search`
* `GET /api/movies/search` - Gets search results