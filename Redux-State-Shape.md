```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
      2: {
         id: 2,
         username: "Demo2",
         email: "demo2@aa.io"
      },
   },
   restaurants: {
      1: {
         ownerId: 1,
         address: "11111 Bubb Rd",
         city: "Sacramento",
         state: "CA",
         country: "US",
         lat: 10,
         lng: 10,
         name: "Chipotle",
         type: "Mexican",
         image: "foo.com"
      },
      2: {
         ownerId: 1,
         address: "111111 Bubb Rd",
         city: "San Fransisco",
         state: "CA",
         country: "US",
         lat: 10,
         lng: 10,
         name: "Panda Express",
         type: "Chinese",
         image: "foo.com"
      }
   },
   menuItems: {
     1: {
       restaurantId: 1,
       name: "chicken",
       price: 9.99,
       description: "chicken",
       image: "foo.com"
     }
   },
   reviews: {
    1: {
      userId: 2,
      restaurauntId: 1,
      review: "Twas good",
      stars: 1
    }
   },
   cart: {
    1: {
      restaurantId: 1,
      userId: 2
    }
   },
   cartItems: {
    cartId: 1,
    menuItemId: 1,
    itemQuantity: 100
   },
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```