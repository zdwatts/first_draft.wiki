Welcome to the medium-clone wiki!
***

## `users`
- `GET /api/users/<id>/stories` gets all stories written by a specific user

## `stories`
- `GET /api/stories` gets all stories visible to logged-in user
- `GET /api/stories/<story_d>` gets one single story, its comments, and its likes 
- `POST /api/stories` creates a story to be added to the site feed

## `likes`
- `POST /api/stories/<story_id>/like` adds a story to a user's liked stories

## `comments`
- `POST /api/stories/<story_id>/comment` adds a comment to a story
