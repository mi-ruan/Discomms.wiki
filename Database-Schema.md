# Database Schema

### 1. _Users_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|     email     | string      | not null, unique, indexed|
|password_digest| string      | not null                 |
|session_token  | string      | not null, unique, indexed|
|   username    | string      | not null, unique         |
| profile_pic   | string      |                          |
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 

* has_many messages
* has_many servers
* has_many channels

### 2. _Messages_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|     content   | string      | not null                 |
| author_id     | integer     | not null, foreign key, indexed|
| channel_id    | integer     | not null, foreign key, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 

* belongs_to a user
* belongs_to a channel

### 3. _Servers_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|  name         | string      | not null,                |
| owner_id      | integer     | not null, foreign key, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 

* belongs_to a user
* has_many channels
* has_many subscribers

### 4. _Channels_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
| server_id     | integer     | not null, foreign key, indexed|
|  name         | string      | not null,                |
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 

* belongs_to a server
* has_many messages

### 5. _ServerSubscription (JoinTable)_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|subscriber_id  | integer     | not null, foreign key, indexed|
| server_id     | integer     | not null, foreign key, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 

* belongs_to a user
* belongs_to a server

