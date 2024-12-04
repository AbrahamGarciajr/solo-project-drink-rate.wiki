## `users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| firstName      | string    |                           |
| lastName       | string    |                           |
| username       | string    | not null,                 |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |


## `bevarage_post`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | integer   | not null              |
| userId      | string    | not null, foreign key |
| drinkName   | string    | not null              |
| brandId     | integer   | not null, foreign key |
| categoryId  | integer   | not null, foreign key |
| img         | string    | not null              |
| oz          | integer   | not null              |
| alc         | integer   | not null              |
| rating      | integer   | not null              |
| cal         | integer   | not null              |
| carbs       | integer   | not null              |
| sodium      | integer   | not null              |
| desc        | string    |                       |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |


* TABLE `beverage_post` FOREIGN KEY (`userId`) REFERENCES `users` (`id`);

* TABLE `beverage_post` FOREIGN KEY (`brandId`) REFERENCES `brand` (`id`);

* TABLE `beverage_post` FOREIGN KEY (`categoryId`) REFERENCES `category` (`id`);

## `brand`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| categoryId    | integer   | not null, foreign key |
| createdAt     | datetime  | not null              |
| updatedAt     | datetime  | not null              |

* TABLE `brand` FOREIGN KEY (`categoryId`) REFERENCES `category` (`id`);



## `category`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| createdAt     | datetime  | not null              |
| updatedAt     | datetime  | not null              |



## `review`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key          |
| beveragePostId| integer   | not null, foreign key          |
| rating        | integer   | not null                       |
| review        | string    | not null                       |
| createdAt     | datetime  | not null                       |
| updatedAt     | datetime  | not null                       |


* TABLE `reviews` FOREIGN KEY (`userId`) REFERENCES `users` (`id`);

* TABLE `reviews` FOREIGN KEY (`beveragePostId`) REFERENCES `beverage_post` (`id`);


