## Users

| column name     | data type  | details                   |   |   |
|-----------------|------------|---------------------------|---|---|
| id              | integer    | not null, primary key     |   |   |
| email           | string     | not null, unique, indexed |   |   |
| password_digest | string     | not null                  |   |   |
| first_name      | string     | not null                  |   |   |
| last_name       | string     | not null                  |   |   |
| location        | string     | not null                  |   |   |
| session_token   | string     | not null, indexed         |   |   |
| created_at      | datetime   | not null                  |   |   |
| updated_at      | datetime   | not null                  |   |   |

* index on email, unique: true
* index on session_token, unique: true
* `has_many :authored_boards`
* `has_many :pins`
* `has_many :follows, :as => :followable`

## Boards

| column name | data type  | details                        |   |   |
|-------------|------------|--------------------------------|---|---|
| id          | integer    | not null, primary key          |   |   |
| author_id   | integer    | not null, indexed, foreign key |   |   |
| name        | string     | not null                       |   |   |
| description | string     | not null                       |   |   |
| created_at  | datetime   | not null                       |   |   |
| updated_at  | datetime   | not null                       |   |   |

* index on user_id
* author_id references user
* `has_many :pins`
* `belongs_to :author`
* `has_many :follows, :as => followable`

## Pins

| column name | data type  | details                        |   |   |
|-------------|------------|--------------------------------|---|---|
| id          | integer    | not null, primary key          |   |   |
| author_id   | integer    | not null, indexed, foreign key |   |   |
| board_id    | integer    | not null, indexed, foreign key |   |   |
| title       | string     | not null                       |   |   |
| link        | string     |                                |   |   |
| description | string     |                                |   |   |
| created_at  | datetime   | not null                       |   |   |
| updated_at  | datetime   | not null                       |   |   |

* index on author_id, board_id
* board_id references board
* author_id references user
* `belongs_to :author`
* `belongs_to :board`

## Follows

| column name     | data type | details               |   |   |
|-----------------|-----------|-----------------------|---|---|
| id              | integer   | not null, primary key |   |   |
| followable_id   | integer   | not null              |   |   |
| followable_type | string    | not null              |   |   |
| created_at      | datetime  | not null              |   |   |
| updated_at      | datetime  | not null              |   |   |

* `index on [:followable_type, :followable_id]`
* `belongs_to :followable, polymorphic: true`

