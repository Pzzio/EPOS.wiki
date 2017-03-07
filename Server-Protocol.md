# Client Class
* [GET] Start Page Loader `/`
* List All Articles
    * Request
        * Path: `/articles`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
        ```
		{
			"articles": [{
				"id": "1234",
				"thumb_img_url": "/pizzaimg/thumb/thumb_1234.svg",
				"name": "Pizza XY"
			}, {
				"id": "1235",
				"thumb_img_url": "/pizzaimg/thumb/thumb_1235.svg",
				"name": "Pizza IO"
			}]
		}
        ```

* Specific Article
    * Request
        * Path: `/article/<id>`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
        ```
         {
         "id":0,
         "name":"Pizza Magherita",
         "img_url":"/pizzaimg/0.svg",
         "thumb_img_url":"/pizzaimg/thumb/0_thumb.svg",
         "desc":"TEXT TEXT",
         "base_ingredients":[
            {
               "id":0
            },
            {
               "id":1
            }
         ],
         "extra_ingredients":[
            {
               "id":2
            },
            {
               "id":3
            }
         ],
         "base_price":5,
         "tax_id":0
      }
        ```

* List Possible Extra Ingredients (actually nonsense)
    * Request
        * Path: `/article/<id>/ingredients`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
        ```
        {
			"extra_ingredients": [{
				"id": "1",
				"name": "Extra 1",
				"price": "1",
				"tax_id": "2"
			}, {
				"id": "2",
				"name": "Extra 2",
				"price": "1",
				"tax_id": "2"
			}]
		}
        ```
* Checkout Cart 
    * Request
        * Path: `/cart/checkout`
        * Method: `POST`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
        ```
		{
			"articles": [{
				"id": 0,
                                "article_id": 0,
                                "amount": 2,
				"extra_ingredients": [{
					"id": "3",
					"amount": "2"
				}, {
					"id": "4",
					"amount": "1"
				}]
			}, {
				"id": "1",
                                "amount": "2",
                                "article_id" : 1,
				"extra_ingredients": [{
					"id": "3",
					"amount": "2"
				}, {
					"id": "4",
					"amount": "1"
				}]
			}],
                        "total_price": 123456 
		}
        ```
    * Respone
        * Statuscode: `200` | `400` | `409` | ``
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
            * On Success
            ```
			{
				"articles": [{
					"id": "1",
					"pizzaId": "1234",
					"amount": "2",
					"base_price": "1.11",
					"tax": "0.19",
					"extra_ingredients": [{
						"id": "3",
						"name": "Extra 3",
						"price": "1",
						"tax": "0.07"
					}, {
						"id": "4",
						"name": "Extra 3",
						"price": "1.5",
						"tax": "0.07"
					}]
				}, {
					"id": "2",
					"pizzaId": "1234",
					"amount": "2",
					"base_price": "1.40",
					"tax": "0.19",
					"extra_ingredients": [{
						"id": "3",
						"name": "Extra 3",
						"price": "1",
						"tax": "0.07"
					}, {
						"id": "4",
						"name": "Extra 3",
						"price": "1.5",
						"tax": "0.07"
					}]
				}]
			}
            ```
            * On Bad Request
            ```
			{
				"error": "Article with Name: XYZ does not exist."
			}
            ```
* [GET]/[POST] Shipping Formular `/shipping`
* [POST] Cancel Shipping `/shipping/cancel`
* [GET] Payment Methods `/payment/methods`
* [POST] Payment Process `/payment`

Possible webhooks for async payment process to 3rd pt. services has to be implemented.vices has to be implemented.