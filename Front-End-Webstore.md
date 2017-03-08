## Using the `Window.localStorage`:
***


* Datamodel
    * Articles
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
    * Ingredients
    ```
    {
	"ingredients":[
		  {
			 "id":0,
			 "name":"Cheese",
			 "thumb_img_url":"/ingredientimg/thumb/thumb_1.svg",
			 "desc":"TEXT TEXT",
			 "tax_id":1
		  },
		  {
			 "id":1,
			 "name":"Garlic",
			 "thumb_img_url":"/ingredientimg/thumb/thumb_2.svg",
			 "desc":"TEXT TEXT",
			 "tax_id":1
		  },
		  {
			 "id":2,
			 "name":"Bacon",
			 "thumb_img_url":"/ingredientimg/thumb/thumb_3.svg",
			 "desc":"TEXT TEXT",
			 "tax_id":1
		  },
		  {
			 "id":3,
			 "name":"Mais",
			 "thumb_img_url":"/ingredientimg/thumb/thumb_4.svg",
			 "desc":"TEXT TEXT",
			 "tax_id":1
		  }
	   ]
    }
    ```
    * Cart
    ```
    {
        "articles":[
            {
                "id":0,
                "ingredients":[
                    {
                        "id":0
                    },
                    {
                        "id":1
                    }
                ]
            },
            {
                "id":0,
                "ingredients":[
                    {
                        "id":0
                    },
                    {
                        "id":1
                    }
                ]
            }
        ],
        "total_price":1234.4321
    }
    ```