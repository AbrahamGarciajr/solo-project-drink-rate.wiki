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
          "alc": 4,
          "oz": 12,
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
          "alc": 4,
          "oz": 12,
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
          "alc": 4,
          "oz": 12,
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
          "alc": 4,
          "oz": 12,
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
* When the logged in user creates a new drink `/create-drink` they will be given a webpage with information to plug in about the drink
  * Require Authentication: true
  * Request
    * Method: POST
    * Route path: /api/create-drink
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
          "alc": 8,
          "oz": 12,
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

 * the drink and category id will be a dropdown menu where they select the category it belongs to and the brand that makes it 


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
          "alc": 8,
          "oz": 12,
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

  * the submitted form should redirect the user to their new post 


### edit a posted drink 
* When the logged in user looks at their drink post `/:drinkId` the drinks info will show along with a button to edit the drink
  * Require Authentication: true
  * Request
    * Method: PUT
    * Route path: /api/:drinkId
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
          "alc": 8,
          "oz": 12,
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

 * the drink and category id will be a dropdown menu where they select the category it belongs to and the brand that makes it 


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
          "alc": 8,
          "oz": 12,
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

  * the submitted form should redirect/refresh the page with the new info

### delete a posted drink 
* When the logged in user creates a new drink `/:drinkId` they will be allowed to delete that drink selection 
  * Require Authentication: true
  * Request
    * Method: DELETE
    * Route path: /api/:drinkId
    * Body: none



  * Successful Response
    * Status Code: 200
    * Headers:
      * Content-Type: application/json
    * Body:


      ```json
       {
        message: "drink was deleted"
      }
      ```

  * the deleted drink should redirect you to the home page

## Reviews

### get the reviews and ratings
* When a user looks at a drink post `/:drinkId` the drinks info will show along with the reviews that are associated with that drink 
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
          "alc": 8,
          "oz": 12,
          "rating" : 4.2,
          "cal": 120,
          "carbohydrates": 8.2,
          "sodium": 130,
          "potassium": 20,
          "desc": "the description can be left blank or the user creating the post can make the desc. but there will be an option for someone who worked 
           for the brand of the drink to provide a description of how it tastes",
           "reviews": [
              "reviewId": {
              "id": 1,
              "rating" : 4,
              "review" : "a sample review for this drink"
            }]
        }
      }
     ```

  * there will be more data returning in the reviews but the data showing is what will be used 

### post a review and rating for any specific drink
* When a user looks at a drink post `/:drinkId` the drinks info will show along with a button that opens a modal to update your review 
  * Require Authentication: true
  * Request
    * Method: PUT
    * Route path: /api/reviews
    * Body: 

     ```json
           "review": 
              {
              "id": 1,
              "beverage_post_id": 1,
              "user_id": 1
              "rating" : 4,
              "review" : "a sample review for this drink. from the new review"
            }
     ```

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
          "alc": 8,
          "oz": 12,
          "rating" : 4.2,
          "cal": 120,
          "carbohydrates": 8.2,
          "sodium": 130,
          "potassium": 20,
          "desc": "the description can be left blank or the user creating the post can make the desc. but there will be an option for someone who worked 
           for the brand of the drink to provide a description of how it tastes",
           "reviews": [
              "reviewId": {
              "id": 1,
              "rating" : 4,
              "review" : "a sample review for this drink. from the new review"
            }]
        }
      }
     ```

  * after pressing submit on the review modal it will refresh the page showing the review and the updated overall rating 


### edit your review and rating 
* When a user looks at a drink post `/:drinkId` the drinks info will show along with a button that opens a modal to create a review for the post 
  * Require Authentication: true
  * Request
    * Method: PUT
    * Route path: /api/reviews
    * Body: 

     ```json
           "review": 
              {
              "id": 1,
              "rating" : 4,
              "review" : "a sample review for this drink. from the updated review"
            }
     ```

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
          "alc": 8,
          "oz": 12,
          "rating" : 4.2,
          "cal": 120,
          "carbohydrates": 8.2,
          "sodium": 130,
          "potassium": 20,
          "desc": "the description can be left blank or the user creating the post can make the desc. but there will be an option for someone who worked 
           for the brand of the drink to provide a description of how it tastes",
           "reviews": [
              "reviewId": {
              "id": 1,
              "rating" : 4,
              "review" : "a sample review for this drink. from the updated review"
            }]
        }
      }
     ```

  * after pressing submit on the update review modal it will refresh the page showing the review and the updated overall rating 


### delete your review and rating
* When a user looks at a drink post `/:drinkId` the drinks info will show along with a button that allows you to delete your review
  * Require Authentication: true
  * Request
    * Method: DELETE
    * Route path: /api/reviews
    * Body: none 

  * Successful Response
    * Status Code: 200
    * Headers:
      * Content-Type: application/json
    * Body:

      ```json
       {"message": "Review deleted"}
      ```

  * after pressing delete button on the review it will update the drinks rating and reviews removing the review the user made

