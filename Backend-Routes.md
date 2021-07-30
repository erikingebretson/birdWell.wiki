## HTML
* `GET /` `StaticPagesController#root`


## API Endpoints

## `users`
* `GET /api/users` - returns the user's information when logging in
* `POST /api/users`- create account

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `carts`
* `GET /api/carts/:id` - returns a cart
* `POST /api/carts` - create a cart 
* `PATCH /api/carts` - update a cart | add or remove
* `DELETE /api/carts/:id` - delete a cart

## `shoes`
* `GET /api/shoes` - returns all shoes
* `GET /api/shoes/:id` - returns a shoe

## `reviews`
* `POST /api/reviews` - create a review
* `GET /api/reviews` - return relevant reviews 