## `User`
| **Column** | **Data Type** | **Details**               |
|------------|---------------|---------------------------|
| `id`         | integer       | not null                  |
| `name` | string        | not null                  |
| `email`     | string        | not null, indexed, unique | 
| `password_digest` | string   | not null                  |
| `session_token` | string     | not null, unique, indexed |
| `created_at` | datetime      | not null                  |
| `updated_at` | datetime      | not null                  |

- index on: `email, unique: true`
- index on: `session_token, unique: true`
- index on: `name`

## `Product`
|  **Column**  | **Data Type** |        **Details**        |
|:------------:|:-------------:|:-------------------------:|
| `id `          |    integer    |          not null         |
| ` created_at` |   datetime    |          not null         |
| ` updated_at`  |   datetime    |          not null         |
|  `description` |     string    |          not null         |
|  `seller_id `|    integer    | not null, unique, indexed |
|` category_id ` | integer       | not null, unique, indexed |
|` product_name` | string        | not null                  |
| `price `       | integer       | not null                  |

- index on: `seller_id, unique: true`
- index on: `category_id, unique: true`
- index on: `price`
- index on: `product_name`

## `Review`
|  **Column**  | **Data Type** |        **Details**        |
|:------------:|:-------------:|:-------------------------:|
| `id `          |    integer    |          not null         |
|  `created_at`  |   datetime    |          not null         |
| ` updated_at ` |   datetime    |          not null         |
|`  comment  `   |     string    |          not null         |
|  `product_id`  |  integer      | not null, unique, indexed |
|  `rating`      | integer       | not null, unique, indexed |
| `reviewer_id`  | integer       | not null, unique, indexed |

- index on: `product_id, unique: true`
- index on: `reviewer_id, unique: true`
- index on: `comment`
- index on: `rating`

## `CartItems`
| **Column** | **Data Type** |        **Details**        |
|:----------:|:-------------:|:-------------------------:|
|` id  `       |    integer    |          not null         |
|  `user_id`   |    integer    | not null, unique, indexed |
|` created_at` |   datetime    |          not null         |
|` updated_at `|   datetime    |          not null         |
|  `quantity`  |    integer    |          not null         |
| `product_id` | integer       | not null, unique, indexed |

- index on: `user_id, unique: true`
- index on: `quantity, indexed`
- index on: `product_id, unique: true`


## `Category`
|   **Column**  | **Data Type** | **Details** |
|:-------------:|:-------------:|:-----------:|
|   `id`          |    integer    |   not null  |
| `category_name` |     string    |   not null  |
|   `created_at`  |    datetime   |   not null  |
|   `updated_at`  |    datetime   |   not null  |

NOTE: There will be no subcategories.
- index on: `category_name`

## `Favorite`
|   **Column**  | **Data Type** |        **Details**        |
|:-------------:|:-------------:|:-------------------------:|
|   `id`      |    integer    |          not null         |
|  `favuser_id` |    integer    | not null, unique, indexed |
|   `created_at`  |    datetime   |          not null         |
|   `updated_at ` |    datetime   |          not null         |
|  `favproduct_id`| integer      | not null, unique, indexed |

- index on: `favuser_id, unique:true`
- index on: `favproduct_id, unique: true`
- `favuser_id` will refer to `user` and `favproduct_id` will refer to `product`



