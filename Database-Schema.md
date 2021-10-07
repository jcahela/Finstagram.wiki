![DB Schema](https://cdn.discordapp.com/attachments/868256808471519292/895793920481562634/unknown.png)

## `Users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| firstname      | string    | not null                  |
| lastname       | string    | not null                  |
| username       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| profilePicture | string    |                           |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

## `Followers_following`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId1        | integer   | not null, unique          |
| userId2        | integer   | not null, unique          |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

`userId1` references `Users.id`
`userId2` references `Users.id`

## `Likes`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null, unique          |
| postId         | integer   | not null, unique          |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

`userId` references `Users.id`
`postId` references `Posts.id`

## `Comments`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null                  |
| postId         | integer   | not null                  |
| description    | text      | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

`userId` references `Users.id`
`postId` references `Posts.id`

## `Posts`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null                  |
| description    | text      |                           |
| content        | text      | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

`userId` references `Users.id`