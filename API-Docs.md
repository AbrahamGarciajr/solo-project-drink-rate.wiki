## Drinks

### get High rated drinks
* The home page `/` should have the most highest rated drinks so it could give the user recommendations
  * Require Authentication: false
  * Request
    * Method: GET
    * Route path: /api/session
    * Body: none


  * Successful Response when there is a logged in user
    * Status Code: 200
    * Headers:
      * Content-Type: application/json
    * Body:


      ```json
      {
        "user": {
          "id": 1,
          "firstName": "John",
          "lastName": "Smith",
          "email": "john.smith@gmail.com",
          "username": "JohnSmith"
        }
      }
      ```


  * Successful Response when there is no logged in user
    * Status Code: 200
    * Headers:
      * Content-Type: application/json
    * Body:


    ```json
    {
      "user": null
    }
    ```


### get drinks from category
### get drinks from a brand
### get specific drink 
### post a drink 
### edit a posted drink 
### delete a posted drink 

## Reviews

### get the reviews and ratings
### post a review and rating for any specific drink
### edit your review and rating 
### delete your review and rating
