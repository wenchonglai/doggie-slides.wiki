# Backend Routes

## HTML
- `GET /slides/about` `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` - returns the information of the current logged in user; if there is no current user, return nil
- `POST /api/users` - sign up
- `GET /api/users/search` - find if user exists

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `docs`
*Currently, this application only supports one doc per user. This doc cannot be deleted.*
- `GET /api/docs/:id` - returns the doc data
- `PATCH /api/docs/:id` - edit a doc

### `slides`
- `GET /api/slides/:id` - returns the slide data
- `POST /api/slides` - add a slide
- `PATCH /api/slides/:id` - edit a slide
- `DELETE /api/slides/:id` - delete a slide
- `PATCH /api/slides/move` - batch reorder the slides the logged in user is accessible to (params: start, end, offset)

### `wrappers`
- `GET /api/wrappers/:id` - returns the wrapper data
- `POST /api/wrappers` - add a wrapper
- `PATCH /api/wrappers/:id` - edit a wrapper
- `DELETE /api/wrappers/:id` - delete a wrapper

### `groups`
- `GET /api/groups/:id` - returns the group data
- `POST /api/groups` - add a group
- `PATCH /api/groups/:id` - edit a group
- `DELETE /api/groups/:id` - delete a group

### `images`
- `GET /api/images/:id` - returns the image data
- `POST /api/images` - add a image
- `PATCH /api/images/:id` - edit a image
- `DELETE /api/images/:id` - delete a image

### `shapes`
- `GET /api/shapes/:id` - returns the shape data
- `POST /api/shapes` - add a shape
- `PATCH /api/shapes/:id` - edit a shape
- `DELETE /api/shapes/:id` - delete a shape

### `textboxes`
- `GET /api/textboxes/:id` - returns the textbox data
- `POST /api/textboxes` - add a textbox
- `PATCH /api/textboxes/:id` - edit a textbox
- `DELETE /api/textboxes/:id` - delete a textbox

### `text_styles`
- `GET /api/text_styles/:id` - returns the text_style data
- `POST /api/text_styles` - add a text_style
- `PATCH /api/text_styles/:id` - edit a text_style
- `DELETE /api/text_styles/:id` - delete a text_style