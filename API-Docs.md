## Drinks

### get High rated drinks
* The home page `/` should have the most highest rated drinks so it could give the user recommendations
  * Require Authentication: false
  * Request
    * Method: GET
    * Route path: /api/home
    * Body: none


  * Successful Response
    * Status Code: 200
    * Headers:
      * Content-Type: application/json
    * Body:


      ```json
      {
        "drinks": [
          "drinkId": {
          "id": 1,
          "drink_name": "modelo",
          "img": "sdljndgojdnf.png",
          "alc": "john.smith@gmail.com",
          "oz": "JohnSmith",
          "rating" : 4.2
        }]
      }
      ```


### get drinks from category
* The when clicking a category the new page `/:categoryId` should 
  * Require Authentication: false
  * Request
    * Method: GET
    * Route path: /api/home
    * Body: none


  * Successful Response
    * Status Code: 200
    * Headers:
      * Content-Type: application/json
    * Body:


      ```json
      {
        "drink": {
          "id": 1,
          "drink_name": "modelo",
          "img": "sdljndgojdnf.png",
          "alc": "john.smith@gmail.com",
          "oz": "JohnSmith",
          "rating" : 4.2
        }
      }
      ```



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
