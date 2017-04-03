# Client Class
* Start Page Loader
    * Request
        * Path: `*/*`
        * Method: `GET`
    * Respone
        * Statuscode: `200` |`404`
        * Payload: Single Page Static Content
   
* List All Articles
    * Request
        * Path: `/articles`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200` | `500` | `304`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
        * Payload:
        ```
		{
		   "articles":[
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
			  },
			  {
				 "id":1,
				 "name":"Pizza Salami",
				 "img_url":"/pizzaimg/1.svg",
				 "thumb_img_url":"/pizzaimg/thumb/1_thumb.svg",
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
			  },
			  {
				 "id":2,
				 "name":"Pizza Terror",
				 "img_url":"/pizzaimg/2.svg",
				 "thumb_img_url":"/pizzaimg/thumb/2_thumb.svg",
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
		   ]
		}
        ```

* List All Ingredients
    * Request
        * Path: `/ingredients`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200` | `500` | `304`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
        * Payload:
        ```
		{
		   "ingredients":[
			  {
				 "id":0,
				 "name":"Cheese",
				 "thumb_img_url":"/ingredientimg/thumb/thumb_1.svg",
				 "desc":"TEXT TEXT",
                                 "price": 0.5,
				 "tax_id":1
			  },
			  {
				 "id":1,
				 "name":"Garlic",
				 "thumb_img_url":"/ingredientimg/thumb/thumb_2.svg",
				 "desc":"TEXT TEXT",
                                 "price": 0.5,
				 "tax_id":1
			  },
			  {
				 "id":2,
				 "name":"Bacon",
				 "thumb_img_url":"/ingredientimg/thumb/thumb_3.svg",
				 "desc":"TEXT TEXT",
                                 "price": 0.5,
				 "tax_id":1
			  },
			  {
				 "id":3,
				 "name":"Mais",
				 "thumb_img_url":"/ingredientimg/thumb/thumb_4.svg",
				 "desc":"TEXT TEXT",
                                 "price": 0.5,
				 "tax_id":1
			  }
		   ]
		}
        ```

* List All Taxes
    * Request
        * Path: `/taxes`
        * Method: `GET`
        * Header:w
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200` | `500` | `304`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
        * Payload:
        ```
		{
		   "taxes":[
			  {
				 "id":0,
				 "type":"VAT_Type_1",
				 "amount":0.19
			  },
			  {
				 "id":1,
				 "type":"VAT_Type_2",
				 "amount":0.07
			  }
		   ]
		}
        ```

* List All Shipping Methods
    * Request
        * Path: `/shippingmethods`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200` | `500` | `304`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
        * Payload:
        ```
		{
		   "order_methods":[
			  {
				 "id":0,
				 "name":"Local Pickup"
			  },
			  {
				 "id":1,
				 "name":"Delivery"
			  }
		   ]
		}
        ```

* List All Payment Methods
    * Request
        * Path: `/paymentmethods`
        * Method: `GET`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
    * Respone
        * Statuscode: `200` | `500` | `304`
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
				 "name":"SofortÃ¼berweisung",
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


* Checkout Cart 
    * Request
        * Path: `/cart/checkout`
        * Method: `POST`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`
        * Payload:
        ```
		{
		   "customer":{
			  "id":0,
			  "type":"Person",
			  "email":"jane-doe@xyz.edu",
			  "first_name":"Jane",
			  "last_name":"Doe",
			  "telephone":"(425) 123-4567",
			  "address":{
				 "addressCountry":"US",
				 "addressLocality":"Seattle",
				 "addressRegion":"WA",
				 "postalCode":"98052",
				 "streetAddress":"20341 Whitworth Institute 405 N. Whitworth"
			  }
		   },
		   "articles":[
			  {
				 "id":0,
				 "article_id":0,
				 "amount":2,
				 "extra_ingredients":[
					{
					   "id":"3",
					   "amount":"2"
					},
					{
					   "id":"4",
					   "amount":"1"
					}
				 ]
			  },
			  {
				 "id":"1",
				 "amount":"2",
				 "article_id":1,
				 "extra_ingredients":[
					{
					   "id":"3",
					   "amount":"2"
					},
					{
					   "id":"4",
					   "amount":"1"
					}
				 ]
			  }
		   ],
		   "total_price":123456,
		   "payment_method_id":1,
		   "order_method_id":2
		}
        ```
    * Respone
        * Statuscode: `200` | `400` | `409` | `404`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice`