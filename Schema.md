# Postgres Database Schema

## Users
| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer | not null, primary key |
| email  | string  | not null, indexed, unique|
|password_digest| string | not null |
|session_token| string| not null, indexed, unique|
| buying_power | integer | not null |
|created_at| datetime | not null |
|updated_at| datetime | not null |

* index on email, unique: true
* index on session_token, unique: true

## Stocks 
| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- |
|id| integer |not null, primary key |
| company_name | string | not null, indexed, unique |
| description | text | not null |
|stock_symbol | string | not null, indexed, unique | 
| price | integer | not null |
|created_at| datetime | not null |
|updated_at| datetime | not null |

* user_id references Users

## Watchlist
| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- |
|id| integer |not null, primary key |
|stock_id| integer | not null |
|user_id| integer | not null |
|created_at| datetime | not null |
|updated_at| datetime | not null |

* stock_id references Stocks

