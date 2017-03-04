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
             articles: [
                        {
                         id: 1234,
                         thumb_img: '/pizzaimg/thumb/thumb_1234.svg',
                         name: 'Pizza XY'
                        },
                        {
                         id: 1235,
                         thumb_img: '/pizzaimg/thumb/thumb_1235.svg',
                         name: 'Pizza IO'
                        },
                        {...}
                       ]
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
			id: 1234,
			name: "Pizza Magerita",
			img: "/pizzaimg/1234.svg",
			description: "TEXT TEXT",
			price: 1.11,
			tax: 0.19,
			ingredients: [
							{id: 1, name: "Cheese"},
							{id: 2,name: "Tomato"}
						 ],
			extra_ingredients: [{id: 3,name: "Extra 1", price : 1}, {id: 4,name: "Champinions", price : 1} ]
		}
        ```

* List Possible Extra Ingredients (perhaps nonsense)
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
                extra_ingredients: [
                    {id: 1,name: "Extra 1", price : 1},
                    {id: 2,name: "Extra 2", price : 1},
                    {...}
                ]
            }
        ```

* Get Current Cart
    * Request
        * Path: `/cart`
        * Method: `GET`
        * Header:
            * Cookie: `x/ias6(/87xask1`
            * Content-Type: `application/com.rosettis.pizzaservice+json`
    * Respone
        * Statuscode: `200`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
        ```
    {
        articles: [
            {
                id: 1,
                pizzaId: 1234,
                amount: 2,
                name: "Pizza Magerita",
                thumb_img: "/pizzapics/thumb/thumb_1234.svg",
                base_price: 1.11,
                tax: 0.19,
                    extra_ingredients: [
                                        {id: 3,name: "Extra 1", price : 1},
                                        {...}
                                        ]
            },
            {...}
        ]
    }
        ```
* Update Current Cart
    * Request
        * Path: `/cart`
        * Method: `UPDATE`
        * Header:
            * Cookie: `x/ias6(/87xask1`
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
        ```
    {
     new_amounts: [
                   {id: 1, amount: 5},
                   {...}
                  ]
    }
        ```
    * Respone
        * Statuscode: `205` | `400`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`

* Add Item to Current Cart
    * Request
        * Path: `/cart/addItem`
        * Method: `POST`
        * Header:
            * Cookie: `x/ias6(/87xask1`
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
        ```
               {
                pizzaId: 1234,
                amount: 2,
                extra_ingredients: [
                                    {id: 3},
                                    {...}
                                   ]
               }
        ```
    * Respone
        * Statuscode: `205` | `400`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload on Error:
        ```
         {
          error: "ERROR_CART_INVALID_ARTICLE_ID"
         }
        ```

* Remove Item from Current Cart
    * Request
        * Path: `/cart/removeItem`
        * Method: `DELETE`
        * Header:
            * Cookie: `x/ias6(/87xask1`
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload:
        ```
               {
                removal_ids: [
                              {id: 1},
                              {id: 3},
                              {...}
                             ]
               }
        ```
    * Respone
        * Statuscode: `205` | `404`
        * Header:
            * Content-Type: `application/com.rosettis.pizzaservice+json`
        * Payload on Error:
        ```
         {
          error: "ERROR_CART_ITEM_NOT_FOUND"
         }
        ```
* Discard Current Cart `/cart/discard`
    * Request
        * Path: `/cart/discard`
        * Method: `POST`
        * Header:
            * Cookie: `x/ias6(/87xask1`
            * Content-Type: `application/com.rosettis.pizzaservice+json`
    * Respone
        * Statuscode: `205`
* [POST] Checkout Cart `/cart/checkout`
* [GET]/[POST] Shipping Formular `/shipping`
* [POST] Cancel Shipping `/shipping/cancel`
* [GET] Payment Methods `/payment/methods`
* [POST] Payment Process `/payment`

Possible webhooks for async payment process to 3rd pt. services has to be implemented.vices has to be implemented.