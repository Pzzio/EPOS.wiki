# Client Class
* [GET] Start Page Loader `/`
* [GET] List All Articles `/articles`
    * Request
			`GET /articles`
    * Respone
    ```
        {
            articles: [
                {
                    id: 1234,
                    thumb_img: '/pizzaimg/1234',
                    name: 'Pizza XY'
                },
                {
                    id: 1235,
                    thumb_img: '/pizzaimg/1235',
                    name: 'Pizza IO'
                },
                {...}
             ]
        }
    ```

* [GET] Specific Article `/article/id`
    * Request:
			`GET /article/<id>`
    * Respone:
    ```
		{
			id: 1234,
			name: "Pizza Magerita",
			img: "/pizzapics/id",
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
* [GET] List Possible Extra Ingredients `/article/id/ingredients`
    * Request:
			`GET /article/<id>/ingredients`
    * Respone:
    ```
        {
            extra_ingredients: [
                {id: 1,name: "Extra 1", price : 1},
                {id: 2,name: "Extra 2", price : 1},
                {...}
            ]
        }
    ```
* [GET]/[Update] Current Cart `/cart`
    * Request:
				`GET /cart`
    * Respone:
    ```
    {
        articles: [
            {
                id: 1,
                pizzaId: 1234,
                name: "Pizza Magerita",
                thumb_img: "/pizzapics/thumb/id",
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

* [POST] Add Item to Current Cart `/cart/addItem`
* [DELETE]  Remove Item from Current Cart `/cart/removeItem`
* [POST] Discard Current Cart `/cart/discard`
* [POST] Checkout Cart `/cart/checkout`
* [GET]/[POST] Shipping Formular `/shipping`
* [POST] Cancel Shipping `/shipping/cancel`
* [GET] Payment Methods `/payment/methods`
* [POST] Payment Process `/payment`

Possible webhooks for async payment process to 3rd pt. services has to be implemented.vices has to be implemented.