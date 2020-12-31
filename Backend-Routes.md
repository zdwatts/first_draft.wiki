Welcome to the fist_draft wiki!
***

## `auth`
- `GET /` authenticates a user
- `POST /login` logs a user in
- `GET /logout` logs a user out
- `POST /signup` creates a new user and logs them in
- `GET /unauthorized` return unauthorized JSON when flask-login authentication fails

## `users`
- `GET /api/users` gets all registered users
- `GET /api/users/:id` gets all stories written by a specific user

## `stories`
- `GET /api/stories` gets story creation form
- `GET /api/stories/:id` gets one single story, its comments, and its likes 
- `POST /api/stories` creates a story to be added to the site feed

## `likes`
- `POST /api/stories/:id/like` adds a story to a user's liked stories

## `comments`
- `POST /api/stories/:id>/comment` adds a comment to a story
