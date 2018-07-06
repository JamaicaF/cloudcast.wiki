# Routes

## HTML
`GET/` `StaticPagesController#root`

## API Endpoints
### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

### `users`
* `POST` `/api/users` - sign up
* `GET` `/api/users/:id` - return specific user info
* `PATCH` `/api/users/:id` - update user profile (user only)

### `cloudcasts`
* `GET` `/api/cloudcasts` - return index of all cloudcasts
* `GET` `/api/cloudcasts/:id` - return specific cloudcast info
* `POST` `/api/cloudcasts` - create a new cloudcast
* `PATCH` `/api/cloudcasts/:id` - update a cloudcast (cloudcast author only)
* `DELETE` `/api/cloudcasts/:id` - remove a cloudcast (cloudcast author only)
***
## Frontend Routes
* `/:username/` - user profile
* `/settings/profile/` - update user profile
* `/:username/:title/` - cloudcast show
* `/upload/` - create a new cloudcast
* `/upload/:username/:title/edit/` - update a cloudcast

Note: Splash page and Cloudcast feed rendered at cloudcast.com.
Modal window for user signup and login.

Usernames and cloudcast show titles are converted to "kebab-case" for frontend routing.