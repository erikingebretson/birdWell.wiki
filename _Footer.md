```{
    entities: {
        users: {
             1: {
                  id: ,
                  username: ,
                  password_digest: ,
                  session_token: ,
                  cart_id: ,
                  review_id: ,
                },
             2: {
                  id: ,
                  username: ,
                  password_digest: ,
                  session_token: ,
                  cart_id: ,
                  review_id: ,
                }
               },
        carts: {
             1: {
                  id: ,
                  user_id: ,
                  product_id: ,
                }, 
             2: {
                  id: ,
                  user_id: ,
                  product_id: ,
                }
               },
        products: {
             1: {
                 id: 1,
                 product_name: ,
                 size: ,
                 colorway: ,
                 price: ,
                 cart_id: ,
                 review_id: 
                 }
               }
        reviews: {
                 id: ,
                 title: ,
                 body: ,
                 stars: ,
                 reviewer_id: ,
                 product_id: 
               }
    session: {
             currentUser: 1
             },
    ui: {
             1: {
                 loading: ,
                 dark_mode: ,
                 cart_modal: 
                }
        },
    errors: {
             ex: 
            }
}```