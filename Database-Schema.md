![AirBnB Database Schema](https://github.com/bellaignacio/airbnb-clone-express/assets/82012357/0faa2199-fe5a-4543-9939-a32fcf422eba)

[Database Schema Diagram](https://dbdiagram.io/d/AirBnB-Database-Schema-640187cc296d97641d851f6b)

## `users`

| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | not null, primary key     |
| firstName       | string     | not null                  |
| lastName        | string     | not null                  |
| email           | string     | not null, unique          |
| username        | string     | not null, unique          |
| hashedPassword  | string     | not null                  |
| createdAt       | datetime   | not null                  |
| updatedAt       | datetime   | not null                  |

## `spots`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| ownerId     | integer   | not null, foreign key |
| address     | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| country     | string    | not null              |
| lat         | decimal   | not null              |
| lng         | decimal   | not null              |
| name        | string    | not null              |
| description | string    | not null              |
| price       | decimal   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `ownerId` references `users` table

## `bookings`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| spotId      | integer   | not null, foreign key |
| startDate   | date      | not null              |
| endDate     | date      | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `userId` references `users` table
* `spotId` references `spots` table

## `reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| spotId      | integer   | not null, foreign key |
| review      | string    | not null              |
| stars       | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `userId` references `users` table
* `spotId` references `spots` table

## `spotImages`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| spotId      | integer   | not null, foreign key |
| url         | string    | not null              |
| preview     | boolean   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `spotId` references `spots` table

## `reviewImages`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| reviewId    | integer   | not null, foreign key |
| url         | string    | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `reviewId` references `reviews` table