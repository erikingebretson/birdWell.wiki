## Frontend Routes

* `/`
    * `HomepageContainer`
    * `Homepage`
        * `TopNavigation` - links to `ShowShow`, ``
        * `HomepageHero`
        * `CollectionsCarousel`   
* `/account`
    * `AccountShowContainer`
    * `UserForm`
        * `LoginForm`
        * `CreateAccountForm`
* `/cart`
    * `CartIndexContainer`
    * `CartIndex`
        * `CartIndexItem`
* `/shoes`
    * `ShoeIndexContainer`
    * `ShoeIndex`
        * `ShoeIndexItem` - links to `ShoeShow`
* `/shoes/:id`
    * `ShowShowContainer`
    * `ShoeShow`
        * `ReviewForm`
