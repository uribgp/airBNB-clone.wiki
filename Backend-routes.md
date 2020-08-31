# HTML
* GET /
    
    * Renders home page
    
    * The home page includes the site's main search bar, the forms for login/signup and links to popular searches
# API Endpoints

### users

* GET api/users/:id

    *  Returns a user based on a wildcard id.

* GET api/users

    * sign-up for an account

### session

* POST api/session

    * Login to your account

* DELETE api/session

     * Logout of your account

### listings
* GET api/listings/:city

   * Returns all listings associated with that city

* GET api/listings/:city/:id

   * Returns an individual listing associated to the city search