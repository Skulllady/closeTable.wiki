![](https://user-images.githubusercontent.com/74742629/140443696-fb4b5b14-201a-41c3-954f-3969f30d6c64.png)
## Main Features

### Users
| column            | data type    | details               |
|-------------------|--------------|-----------------------|
| id                | integer      | not null, primary key |
| username          | varchar(50)  | not null, unique      |
| email             | varchar(255) | not null, unique      |
| hashedPassword    | varchar      | not null              |
| profilePhoto      | varchar      | not null              |
| createdAt         | timestamp    | not null              |
| updatedAt         | timestamp    | not null              |

### Reservations
| column         | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| userId         | integer      | not null              |
| restaurantId   | integer      | not null              |
| numberOfPeople | integer      | not null              |
| startTime      | time         | not null              |
| date           | date         | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

### Restaurants
| column           | data type    | details               |
|------------------|--------------|-----------------------|
| id               | integer      | not null, primary key |
| name             | varchar      | not null              |
| address          | varchar      | not null              |
| latitude         | float        | not null              |
| longitude        | float        | not null              |
| phoneNumber      | varchar      | not null              |
| hoursOfOperation | varchar      | not null              |
| pricing          | varchar      | not null              |
| capacity         | integer      |                       |
| menu             | varchar      | not null              |
| image            | varchar      | not null              |
| cuisine          | varchar      | not null              |
| description      | varchar      | not null              |
| diningOption     | varchar      | not null              |
| createdAt        | timestamp    | not null              |
| updatedAt        | timestamp    | not null              |

### Reviews
| column         | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| userId         | integer      | not null              |
| restaurantId   | integer      | not null              |
| reservationDate| date         | not null              |
| rating         | integer      | not null              |
| review         | varchar      | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |
