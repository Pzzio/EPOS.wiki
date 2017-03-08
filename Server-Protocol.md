# Client Class
* Start Page Loader `/`
    * Request
        * Path: `*/*`
        * Method: `GET`
        * Header:
            * Content-Type: NOT `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200` |`404`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
        * Payload: Single Page Static Content
   
* List All Articles
    * Request
        * Path: `/articles`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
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
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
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
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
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
            * Content-Type: `application/com.rosettis.pizzaservice`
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
        * Statuscode: `200` | `400` | `409` | `404`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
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
            
* Payment Methods `/cart/methods`
    * Request
        * Path: `/cart/methods`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
        * Payload:
        ```
        {
            "payment_methods":[
                {
                    "id":0,
                    "name":"PayPal",
                    "location":"/payment/paypal"
                },
                {
                    "id":1,
                    "name":"Sofortüberweisung",
                    "location":"/payment/sofortueberweisung"
                },
                {
                    "id":2,
                    "name":"CCBill",
                    "location":"/payment/ccbill"
                },
                {
                    "id":3,
                    "name":"100% FREE NO VIRUS GRATIS GRATUITO 100% LEGIT DOWNLOAD NOW!",
                    "location":"/payment/free"
                }
            ]
        }
        ```
        
* Order Methods `/cart/orders/methods`
    * Request
        * Path: `/payment/methods`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
        * Payload:
        ```
        {
            "order_methods":[
                {
                    "id":0,
                    "name":"Local Order"
                },
                {
                    "id":1,
                    "name":"Telephone Order"
                },
                {
                    "id":2,
                    "name":"Online Order"
                }
            ]
        }
        ```