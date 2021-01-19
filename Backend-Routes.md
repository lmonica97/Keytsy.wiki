### ` HTML `
+ `GET / ` - `StaticPagesController#root`

## ` API ENDPOINTS: `

### ` Users `
+ ` GET /api/users/:user_id ` - Presents User profile page with displayed name, and items they have for sale if they have items for sale.
+ ` POST /api/users ` - Creating new User!

### ` Session `
+ ` POST /api/session ` - User log-in.
+ ` DELETE /api/session ` - User log-out.

### ` Product ` 
+ `GET /api/categories/:category_id/products ` - Displays all the products for that specific category.
+ `GET /api/categories/:category_id/products/:product_id` - Display the product with that specific ID.

NOTE: I am planning on not allowing users to add/edit/delete categories and leaving them to be embedded to my backend.

### ` Review `
+ `GET /api/categories/:category_id/products/:product_id/reviews` - Display of all the reviews for that specific product.
+ `PATCH /api/categories/:category_id/products/:product_id/reviews/:review_id ` - User editing their own existing review for that specific product.
+ `POST /api/categories/:category_id/products/:product_id/reviews` - User is writing a review for that specific product.

NOTE: review does not include a GET because it would be nested with products and will be rendered with products. 

### ` Shopping Cart `
+ `GET /api/cart ` - Displays everything that is currently in cart.
+ `PATCH /api/cart/:cartId ` - User is editing the items housed inside the cart.
+ `DELETE /api/cart/:cartId ` - User is removing an existing item inside the cart.


### ` Favorites `
+ `POST /api/favorites ` - User favorites a product.
+ `DELETE /api/favorites/:favoriteId ` - User de-favorites a product.

NOTE: Favorites do not include GET/PATCH routes because it will be rendered with the product's show page.  


