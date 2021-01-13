### ` GET `
+ `GET / ` - `StaticPagesController#root`

### ` Users `
+ ` GET /api/users ` - Presents User profile page with displayed name, and items they have for sale if they have items for sale.
+ ` POST /api/users ` - User sign up page!

### ` Session `
+ ` POST /api/session ` - User log-in.
+ ` DELETE /api/session ` - User log-out.

### ` Product ` 
+ `GET /api/products` - Display of all the products.
+ `GET /api/products/:productId` - Display the product with that specific ID.
+ `POST /api/products` - User is creating a new product to add.
+ `PATCH /api/products/:productId` - User can edit existing product's attributes.
+ `DELETE /api/products/:productId` - User removes existing product

### ` Review `
+ `POST /api/products/:productId/review` - User is creating a review for that specific product.
+ `DELETE /api/products/:productId/review/:reviewId ` - User is removing an existing review for a product.

NOTE: review does not include a GET because it would be nested with products and will be rendered with products. 

### ` Shopping Cart `
+ `GET /api/cart ` - Displays everything that is currently in cart.
+ `PATCH /api/cart/:cartId ` - User is editing the items housed inside the cart.
+ `DELETE /api/cart/:cartId ` - User is removing an existing item inside the cart.

NOTE: I am not sure if PATCH/DELETE routes should include an id..

### ` Category `
+ `GET /api/categories/:categoryId/products ` - Displays all the products for that specific category.
+ `GET /api/categories ` - Display of all the categories.

NOTE: I am planning on not allowing users to add/edit/delete categories and leaving them to be embedded to my backend.

### ` Favorites `
+ `POST /api/favorites ` - User favorites a product.
+ `DELETE /api/favorites/:favoriteId ` - User de-favorites a product.

NOTE: Favorites do not include GET/PATCH routes because it will be rendered with the product's show page.  


