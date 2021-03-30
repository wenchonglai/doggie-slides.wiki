# Postgres Database Schema

## `users`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- index on `email, unique: true`
- index on `session_token, unique: true`

## `files`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|owner_id|integer|not null, indexed, **foreign key**|
|width|integer|not null|
|height|integer|not null|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- `owner_id` references `users`
- index on `owner_id`

## `slides`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|file_id|integer|not null, indexed, **foreign key**|
|page_num|integer|not null|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- `file_id` references `files`
- index on `file_id`

## `groups`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|slide_id|integer|not null, indexed, **foreign key**|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- `slide_id` references `slides`
- index on `slide_id`

## `wrappers`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|slide_id|integer|not null, indexed, **foreign key**|
|group_id|integer|indexed, **foreign key**|
|order|integer|not null, indexed|
|x0|integer|not null, indexed|
|y0|integer|not null, indexed|
|x1|integer|not null, indexed|
|y1|integer|not null, indexed|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- `slide_id` references `slides`
- index on `slide_id`
- `group_id` references `groups`
- index on `group_id`
- index on `x0`
- index on `y0`
- index on `y1`
- index on `y1`

## `diagrams`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|wrapper_id|integer|not null, indexed, **foreign key**|
|type|string|not null|
|path_string|text|not null|
|style_string|text|not null|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- `wrapper_id` references `wrappers`
- index on `wrapper_id, unique: true`

## `images`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|wrapper_id|integer|not null, indexed, **foreign key**|
|url/blob|TBD|not null|
|width|integer|not null|
|height|integer|not null|
|offset_x|integer|not null|
|offset_y|integer|not null|
|scale_x|integer|not null|
|scale_y|integer|not null|
|style_string|text|not null|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- `wrapper_id` references `wrappers`
- index on `wrapper_id, unique: true`

## `text_boxes`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|wrapper_id|integer|not null, indexed, **foreign key**|
|text|text|not null|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- `wrapper_id` references `wrappers`
- index on `wrapper_id, unique: true`

## `text_styles`
|column name|data type|details|
|-|-|-|
|*id*|*integer*|*not null, primary key*|
|textbox_id|integer|not null, indexed, **foreign key**|
|style_string|text|not null|
|offset|integer|not null|
|*created_at*|*datetime*|*not null*|
|*updated_at*|*datetime*|*not null*|
- `textbox_id` references `textboxs`
- index on `textbox_id`
