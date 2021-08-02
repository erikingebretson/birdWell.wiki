## Frontend Routes

* `/`
    * `HomepageContainer`
    * `Homepage`
        * `TopNavigation` - links to `/shoes`, `/cart`, `/account`
        * `HomepageHero`
        * `CollectionsCarousel`   
* `/account`
    * `AccountShowContainer`
        * `Account`
    * `AccountForms`
        * `LoginForm`
        * `SignUpForm`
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
        * `ReviewIndex`
        * `ReviewForm`
