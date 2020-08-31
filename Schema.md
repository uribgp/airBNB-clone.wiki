Users:
| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| email | string | not null, indexed, unique | 
| session_token |string|not null, indexed, unique |
|password|string|not null|
|created_at | datetime | not null |
|updated_at | datetime | not null |

Listings:
| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| type | string | not null |
| max_occupancy | integer | not null |
| location | string | not null |
| booked | datetime |  |
|created_at | datetime | not null |
|updated_at | datetime | not null |

Bookings:
| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| user_id | integer | not null|
| listing_id | integer | not null |
| booked | datetime | not null