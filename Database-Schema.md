## USERS
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        id       |  integer  |   not null, primary key   |
|     username    |   string  | not null, indexed, unique |
|    first_name   |   string  |          not null         |
|    last_name    |   string  |          not null         |
|      email      |   string  | not null, indexed, unique |
| password_digest |   string  |          not null         |
|  session_token  |   string  | not null, indexed, unique |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## COMPANIES

## WATCHLISTS

## PORTFOLIOS

## POSITIONS