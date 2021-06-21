<a data-flickr-embed="true" href="https://www.flickr.com/photos/193354503@N08/51262050393/in/dateposted-public/" title="Screenshot 2021-06-21 085203"><img src="https://live.staticflickr.com/65535/51262050393_fa0fd59d64_b.jpg" width="1024" height="630" alt="Screenshot 2021-06-21 085203"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

# Database Schema

## `users`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| userName | string | not null, unique |
| email   | string | not null, unique |
| hashedPassword | string (binary) | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |



## `spots`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| address | varchar | not null |
| city | varchar | not null |
| state | varchar | not null |
| country | varchar | not null |
| lat | decimal | not null |
| lng | decimal | not null |
| spotName | varchar | not null |
| price | decimal | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `users` table





## `reviews`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, unique |
| spotId   | integer | not null, unique |
| review | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `users` table
* `spotId` references `spots` table





## `bookings`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| spotId | integer | not null, unique |
| userId | integer | not null, unique |
| startDate | datetime | not null |
| endDate | datetime | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `spotId` references `spots` table
* `userId` references `users` table





## `images`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| spotId | integer | not null, unique |
| url | varchar | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `spotId` references `spots` table