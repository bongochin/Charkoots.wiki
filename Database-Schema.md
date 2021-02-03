![Screen Shot 2021-02-02 at 7 29 51 PM](https://user-images.githubusercontent.com/67714242/106680742-18744800-658d-11eb-8349-84df8d3fa2f8.png)
_[Designed via DbDesigner.net](https://app.dbdesigner.net/designer/schema/390085)_

Navigate to:
- [Users](#users)
- [Orders](#orders)
- [Users_Orders](#users_orders)
- [Boards](#boards)
- [Board_Items](#board-items)
- [Wines](#wines)

## `Users`

| Column Name          | Data Type    | Details                   |
|:---------------------|:------------:|:--------------------------|
| `id`                 | integer      | not null, primary key     |
| `email`              | string(255)  | not null, unique          |
| `hashed_password`    | string(255)  | not null                  |
| `first_name`         | string(50)   | not null                  |
| `last_name`          | string(50)   | not null                  |
| `address1`           | string(255)  | not null                  |
| `address2`           | string(255)  | not null                  |
| `city`               | string(50)   | not null                  |
| `state`              | string(2)    | not null                  |
| `zip_code`           | string(10)   | not null                  |
| `created_at`         | datetime     | not null                  |
| `updated_at`         | datetime     | not null                  |

- unique constraint on `email`
- SQLAlchemy `Orders` `relationship` via `Users_Orders`


## `Orders`

| Column Name          | Data Type    | Details                   |
|:---------------------|:------------:|:--------------------------|
| `id`                 | integer      | not null, primary key     |
| `board_id`           | integer      | not null, foreign key     |
| `wine_id`            | integer      | not null, foreign key     |
| `shipping_address1`  | string(255)  | not null                  |
| `shipping_address2`  | string(255)  | not null                  |
| `shipping_city`      | string(50)   | not null                  |
| `shipping_state`     | string(2)    | not null                  |
| `shipping_zip_code`  | string(5)    | not null                  |
| `created_at`         | datetime     | not null                  |
| `updated_at`         | datetime     | not null                  |

- `board_id` references `Boards` table as a `foreign key`
- `wine_id` references `Wines` table as a `foreign key`
- SQLAlchemy `Orders` `relationship` via `Users_Orders`


## `Users_Orders`

| Column Name          | Data Type    | Details                   |
|:---------------------|:------------:|:--------------------------|
| `id`                 | integer      | not null, primary key     |
| `user_id`            | integer      | not null, foreign key     |
| `order_id`           | integer      | not null, foreign key     |

- `user_id` references `Users` table as a `foreign key`
- `order_id` references `Orders` table as a `foreign key`
- SQLAlchemy `Users` `relationship`
- SQLAlchemy `Orders` `relationship`


## `Boards`

| Column Name          | Data Type    | Details                   |
|:---------------------|:------------:|:--------------------------|
| `id`                 | integer      | not null, primary key     |
| `board_name`         | string       | not null, unique          |
| `board_description`  | textarea     |                           |
| `board_cost`         | integer      |                           |
| `meat1`              | integer      | not null, foreign key     |
| `meat2`              | integer      | not null, foreign key     |
| `meat3`              | integer      | not null, foreign key     |
| `cheese1`            | integer      | not null, foreign key     |
| `cheese2`            | integer      | not null, foreign key     |
| `cheese3`            | integer      | not null, foreign key     |
| `cracker`            | integer      | not null, foreign key     |
| `fruit`              | integer      | foreign key               |
| `nut`                | integer      | foreign key               |
| `spread`             | integer      | foreign key               |
| `created_at`         | datetime     | not null                  |
| `updated_at`         | datetime     | not null                  |

- unique constraint on `board_name`
- `meat1`, `meat2`, `meat3`, `cheese1`, `cheese2`, `cheese3`, `cracker`, `fruit`, `nut` references `Board_Items` table as a foreign key
- SQLAlchemy `Orders` `relationship`


## `Board_Items`

| Column Name          | Data Type    | Details                   |
|:---------------------|:------------:|:--------------------------|
| `id`                 | integer      | not null, primary key     |
| `item_type`          | string(50)   | not null                  |
| `item_name`          | string(50)   | not null, unique          |
| `item_image`         | string(1000) | not null                  |
| `item_description`   | textarea     |                           |
| `boldness`           | integer      | not null                  |
| `sharpness`          | integer      | not null                  |
| `saltiness`          | integer      | not null                  |
| `spiciness`          | integer      | not null                  |
| `sweetness`          | integer      | not null                  |

- unique constraint on `item_name`
- SQLAlchemy `Boards` `relationship`


## `Wines`

| Column Name          | Data Type    | Details                   |
|:---------------------|:------------:|:--------------------------|
| `id`                 | integer      | not null, primary key     |
| `wine_type`          | string(50)   | not null                  |
| `wine_name`          | string(50)   | not null, unique          |
| `wine_image`         | string(1000) | not null                  |
| `wine_description`   | textarea     |                           |
| `wine_cost`          | integer      |                           |
| `boldness`           | integer      | not null                  |
| `sharpness`          | integer      | not null                  |
| `saltiness`          | integer      | not null                  |
| `spiciness`          | integer      | not null                  |
| `sweetness`          | integer      | not null                  |

- unique constraint on `wine_name`
- SQLAlchemy `Orders` `relationship`