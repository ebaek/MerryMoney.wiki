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

## COMPANIES
|   Column Name  | Data Type |          Details          |
|:--------------:|:---------:|:-------------------------:|
|       id       |  integer  |   not null, primary key   |
|  company_name  |   string  |     not null, indexed     |
|     ticker     |   string  | not null, indexed, unique |
|       ceo      |   string  |          not null         |
|    employees   |  integer  |          not null         |
|   market_cap   |   float   |          not null         |
|    pe_ratio    |   float   |          not null         |
| dividend_yield |   float   |          not null         |
|   created_at   |  datetime |          not null         |
|   updated_at   |  datetime |          not null         |

* company belongs to a portfolio
* company has many watchers (users)
* company has many transactions

## WATCHLISTS

## PORTFOLIOS

## POSITIONS