CREATE TABLE `beverage_post` (
  `id` integer PRIMARY KEY,
  `user_id` integer,
  `drink_name` varchar(255),
  `brand_id` integer,
  `category_id` integer,
  `img` varchar(255),
  `oz` float,
  `body` text,
  `alc` float,
  `rating` float,
  `cal` integer,
  `carbohydrates` float,
  `sodium` integer,
  `potassium` integer,
  `desc` text,
  `created_at` timestamp
);

CREATE TABLE `users` (
  `id` integer PRIMARY KEY,
  `username` varchar(255),
  `email` varchar(255),
  `password` varchar(255),
  `created_at` timestamp
);

CREATE TABLE `brand` (
  `id` integer PRIMARY KEY,
  `name` varchar(255),
  `category_id` integer,
  `created_at` timestamp
);

CREATE TABLE `category` (
  `id` integer PRIMARY KEY,
  `name` varchar(255),
  `created_at` timestamp
);

CREATE TABLE `reviews` (
  `id` integer PRIMARY KEY,
  `user_id` integer,
  `beverage_post_id` integer,
  `rating` integer,
  `review` text,
  `created_at` timestamp
);

ALTER TABLE `beverage_post` ADD FOREIGN KEY (`user_id`) REFERENCES `users` (`id`);

ALTER TABLE `beverage_post` ADD FOREIGN KEY (`brand_id`) REFERENCES `brand` (`id`);

ALTER TABLE `beverage_post` ADD FOREIGN KEY (`category_id`) REFERENCES `category` (`id`);

ALTER TABLE `brand` ADD FOREIGN KEY (`category_id`) REFERENCES `category` (`id`);

ALTER TABLE `reviews` ADD FOREIGN KEY (`user_id`) REFERENCES `users` (`id`);

ALTER TABLE `reviews` ADD FOREIGN KEY (`beverage_post_id`) REFERENCES `beverage_post` (`id`);