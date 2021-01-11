## **Users Table**
| **Column** | **Data Type** | **Details**               |
|------------|---------------|---------------------------|
| id         | integer       | not null                  |
| first_name | string        | not null                  |
| email      | string        | not null, indexed, unique | 
| password_digest | string   | not null                  |
| session_token | string     | not null, unique          |
| created_at | datetime      | not null                  |
| updated_at | datetime      | not null                  |

- email indexed, unique: true
- session_token, unique: true

## **Product**
|  **Column**  | **Data Type** |        **Details**        |
|:------------:|:-------------:|:-------------------------:|
|      id      |    integer    |          not null         |
|  created_at  |   datetime    |          not null         |
|  updated_at  |   datetime    |          not null         |
|  description |     string    |          not null         |
|    seller_id |    integer    | not null, unique, indexed |
| category_id  | integer       | not null, unique, indexed |
| product_name | string        | not null                  |
| buyer_id     | string        | not null, unique, indexed |
| price        | integer       | not null                  |

- buyer_id indexed, unique: true
- seller_id indexed, unique: true
- category_id indexed, unique: true

## **Review** 
|  **Column**  | **Data Type** |        **Details**        |
|:------------:|:-------------:|:-------------------------:|
|      id      |    integer    |          not null         |
| revproduct_id|     integer   | not null, unique, indexed |
|  created_at  |   datetime    |          not null         |
|  updated_at  |   datetime    |          not null         |
|  comment     |     string    |          not null         |
|  reviewer_id |    integer    | not null, unique, indexed |
| rating       | integer       | not null                  |

- revproduct_id indexed, unique: true
- reviewer_id indexed, unique: true

## **Shopping Cart**
| **Column** | **Data Type** |        **Details**        |
|:----------:|:-------------:|:-------------------------:|
|     id     |    integer    |          not null         |
|  shopee_id |    integer    | not null, unique, indexed |
| created_at |   datetime    |          not null         |
| updated_at |   datetime    |          not null         |
|  quantity  |    integer    |          not null         |
| item_id    |    integer    | not null, unique, indexed |
| seller_id  |    integer    | not null, unique, indexed |

- seller_id indexed, unique: true
- shopee_id indexed, unique: true
- item_id indexed, unique: true

## **Category** 
|   **Column**  | **Data Type** | **Details** |
|:-------------:|:-------------:|:-----------:|
|       id      |    integer    |   not null  |
| category_name |     string    |   not null  |
|   created_at  |    datetime   |   not null  |
|   updated_at  |    datetime   |   not null  |


## **Favorites**
|   **Column**  | **Data Type** |        **Details**        |
|:-------------:|:-------------:|:-------------------------:|
|       id      |    integer    |          not null         |
|  favoritee_id |    integer    | not null, unique, indexed |
|   created_at  |    datetime   |          not null         |
|   updated_at  |    datetime   |          not null         |
| favproduct_id |    datetime   | not null, unique, indexed |

- favoritee_id indexed, unique:true
- favproduct_id indexed, unique:true


