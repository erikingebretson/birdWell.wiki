```{
    entities: {
        users: {
             1: {
                  id: 1,
                  username: eample@yahoo.com,
                  password_digest: ex1234,
                  session_token: ex5678,
                  cart_id: 1,
                  review_id: [],
                }
               },
        carts: {
             1: {
                  id: 1,
                  user_id: 1,
                  product_id: [1,2,3,3],
                }
               },
        products: {
             1: {
                 id: 1,
                 product_name: Tree Runner,
                 size: [6,7,8,9,10,11],
                 colorway: ['Chamonix', 'Mist', 'Navy Night'],
                 price: 95,
                 cart_id: [1],
                 review_id: []
                 }
               }
        reviews: {
                 id: 1,
                 title: "So comfy!",
                 body: "I am sample review body text about how comfortable these shoes are! Bought them and do not regret it, will buy 1,000,000 more pairs, no doubt!",
                 stars: 5,
                 reviewer_id: 1,
                 product_id: 1
               }
    session: {
             currentUser: 1
             },
    ui: {
             1: {
                 loading: true/false,
                 dark_mode: true/false,
                 cart_toggle: true/false
                }
        },
    errors: {
             account-creation: 'Required fields cannot be blank.',
             review-input: 'Review cannot be blank.'
            }
}```