### ` HTML `
+ `GET / ` - `StaticPagesController#root`

## ` API ENDPOINTS: `

### ` Users `
+ ` GET /api/users/:id ` - Presents User profile page with displayed name, and items they have for sale if they have items for sale.
+ ` POST /api/users ` - Create new User

### ` Session `
+ ` POST /api/session ` - User log-in.
+ ` DELETE /api/session ` - User log-out.

### ` Product ` 
+ `GET /api/products ` - Display of all products in DB
+ `GET /api/products/{search_input} ` - Display products that match what was searched.  
+ `GET /api/categories/:category_id/products ` - Displays all the products for that specific category.
+ `GET /api/categories/:category_id/products/:id` - Display the product with that specific ID.

NOTE: I am planning on not allowing users to add/edit/delete categories and leaving them to be embedded to my backend.

### ` Review `
+ `GET /api/products/:product_id/reviews` - Display of all the reviews for that specific product.
+ `PATCH /api/products/:product_id/reviews/:id ` - User editing their own existing review for that specific product.
+ `POST /api/products/:product_id/reviews` - User is writing a review for that specific product.
+ `DELETE /api/products/:product_id/reviews/:id ` - User delete their existing review for that specific product.

NOTE: review does not include a GET (show) and will be rendered with product's show page

### ` Shopping Cart `
+ `GET /api/cart ` - Displays everything that is currently in cart.
+ `PATCH /api/cart/:id ` - User is editing the items housed inside the cart.
+ `DELETE /api/cart/:id ` - User is removing an existing item inside the cart.


### ` Favorites `
+ `POST /api/favorites ` - User favorites a product.
+ `DELETE /api/favorites/:id ` - User de-favorites a product.

NOTE: Favorites do not include GET/PATCH routes because it will be rendered with the product's show page.  


