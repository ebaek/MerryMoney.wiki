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
|    created_at   |  datetime |          not null         |
|    updated_at   |  datetime |          not null         |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* user has many watchlists

## COMPANIES
|   Column Name  | Data Type |          Details          |
|:--------------:|:---------:|:-------------------------:|
|       id       |  integer  |   not null, primary key   |
|     ticker     |   string  | not null, indexed, unique |
|   created_at   |  datetime |          not null         |
|   updated_at   |  datetime |          not null         |

* company has many watchers (users)
* company has many transactions

## WATCHLISTS
| column name | data type |                 details                |
|:-----------:|:---------:|:--------------------------------------:|
|      id     |  integer  |          not null, primary key         |
|  watcher_id |  integer  | not null, indexed, foreign key, unique |
|  created_at |  datetime |                not null                |
|  updated_at |  datetime |                not null                |

* company belongs to a watcher (user)
* watchlist has many companies

## WATCHLISTS & COMPANIES JOINS TABLE
| column name | data type |                 details                |
|:-----------:|:---------:|:--------------------------------------:|
|      id     |  integer  |          not null, primary key         |
|watchlist_id |  integer  | not null, indexed, foreign key, unique |
|  company_id |  integer  | not null, indexed, foreign key, unique |

## WATCHLISTS & PORTFOLIOS JOINS TABLE
| column name | data type |                 details                |
|:-----------:|:---------:|:--------------------------------------:|
|      id     |  integer  |          not null, primary key         |
|watchlist_id |  integer  | not null, indexed, foreign key, unique |
|portfolio_id | integer   | not null, indexed, foreign key, unique |

## TRANSACTIONS
|   column name  | data type |             details            |
|:--------------:|:---------:|:------------------------------:|
|       id       |  integer  |      not null, primary key     |
|     user_id    |  integer  | not null, indexed, foreign key |
|   company_id   |  integer  | not null, indexed, foreign key |
|      date      |    date   |            not null            |
| purchase_price |   float   |            not null            |
|   created_at   |  datetime |            not null            |
|   updated_at   |  datetime |            not null            |

* position belongs to a user
* position belongs to a company
