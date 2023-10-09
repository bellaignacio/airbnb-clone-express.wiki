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
| userId     | integer   | not null, foreign key |
| spotId     | integer   | not null, foreign key |

| address     | string    | not null              |


## `reviews`

## `spotImages`

## `reviewImages`