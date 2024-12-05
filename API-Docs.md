## Drinks

### get High rated drinks
* The home page `/` should have the most highest rated drinks in a list so it could give the user recommendations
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
* When clicking a category the new page `/:categoryId` should give a list of all drinks in that category
  * Require Authentication: false
  * Request
    * Method: GET
    * Route path: /api/:categoryId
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



### get drinks from a brand
* When clicking a category and selecting a brand the new page `/:categoryId/:brandId` should give a list of all drinks of a specific brand
  * Require Authentication: false
  * Request
    * Method: GET
    * Route path: /api/:categoryId/:brandId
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
  * the drinks will give more key/value pairs but I will only display the ones listed, category and brand id's will also be included 


### get specific drink 
* When clicking on a specific drink the new page `/:drinkId` should give me all the data of the drink
  * Require Authentication: false
  * Request
    * Method: GET
    * Route path: /api/:drinkId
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
          "user_id": 1,
          "brand_id": 2,
          "category_id": 2,
          "drink_name": "modelo",
          "img": "sdljndgojdnf.png",
          "alc": "john.smith@gmail.com",
          "oz": "JohnSmith",
          "rating" : 4.2,
          "cal": 120,
          "carbohydrates": 8.2,
          "sodium": 130,
          "potassium": 20,
          "desc": "the description can be left blank or the user creating the post can make the desc. but there will be an option for someone who worked 
           for the brand of the drink to provide a description of how it tastes"

        }
      }
      ```

### post a drink 
### edit a posted drink 
### delete a posted drink 

## Reviews

### get the reviews and ratings
### post a review and rating for any specific drink
### edit your review and rating 
### delete your review and rating
