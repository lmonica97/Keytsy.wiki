```JS
{
    entities: {
        user: {
            1: {
              id: 1,
              name: "Monica",
              email: "lmonica97@ymail.com",
              favorites: [5, 17],
              review: [1, 23],      
            },
        },
        favorites: {
            5: {
              id: 5,
              favoriteeId: 1,
              favproductId: 30,
            },
            17: {
              id: 17,
              favoriteeId: 1,
              favproductId: 1,
            },
        },
        category: {
            3: {
              id: 3,
              categoryName: "Clothing",
            },
            10: {
              id: 10,
              categoryName: "Art",
            },
        },
        product: {
            1: {
              id: 1,
              productName: "Artisan Rose KeyCap",
              sellerId: 15,
              description: "A keycap with rose inside, housed in resin.",
              categoryId: 10,
              reviews: [1, 3, 4],
              rating: 4.5,
            },
            30: {
              id: 30,
              productName: "Hand-Knit Scarf",
              sellerId: 20,
              description: "A warm scarf made of high quality cotton to keep you warm during the winder days",
              categoryId: 3,
              reviews: [5, 1, 2],
              rating: 5,
            },
        },
        review: {
            1: {
              id: 1,
              revproductId: 2,
              reviewerId: 1,
              comment: "This product was life changing!! Would definitely recommend",
              rating: 5,
            },
            23: {
              id: 23,
              revproductId: 4,
              reviewerId: 1,
              comment: "This item isnt as it is described as..",
              rating: 1,
            },
        },
        shoppingCart: {
            1: {
              id: 1,
              itemId: 2,
              quantity: 1,
              shopeeId: 1,
              sellerId: 30,
              itemPrice: 4.99,
            },
            2: {
              id: 2,
              itemId: 5,
              quantity: 2,
              shopeeId: 1,
              sellerId: 30,
              itemPrice: 10.99,
            },
        },
        ui: {
          loading: true/false,
          modal: true/false,
        },
        errors: {
            login: ["Incorrect email and/or password! Please try again."],
            productForm: ["Please make sure there is nothing empty!"],
            shoppingCart: ["There is currently no items in the cart!"],
            sellerPage: ["This user currently has nothing for sale!"],
        },
        session: { currentUserId: 15 }
    }
}
```