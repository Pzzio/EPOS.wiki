* Dynamic Data
    * Business Data
        * Articles
			* Article
			```
			{
			 articles: [
			 		    {
						 id: 1234,
						 name: "Pizza Magherita",
						 img: "/pizzaimg/1234.svg",
						 thumb_img: "/pizzaimg/thumb/1234_thumb.svg",
						 desc: "TEXT TEXT",
						 base_ingredients: [
										    {
											 id: 1
											},
										    {
											 id: 2
											},
										    {...}
										   ],
						 extra_ingredients: [
											 {
											  id: 3
											 },
											 {
											  id: 4
											 },
											 {...}
										    ],
						 base_price: 5,
						 tax_id: 4321
						}
						,
						{...}
					   ]
			}
			```
			* Zutat
			```
			{
			 ingredients: [
						   {
						    id: 1,
						    name: "Pizza Magherita",
						    thumb_img: "/ingredientimg/thumb/thumb_1.svg",
						    desc: "TEXT TEXT",
						    tax_id: 5432
						   },
						   {...}
						  ]
			}
			```
			* Mehrwertsteuer
			```
			{
			 taxes: [
					 {
					  id:1,
					  type: "VAT_Type_1"
					  amount: 0.19,
				  	 },
					 {
					  id:2,
					  type: "VAT_Type_2"
					  amount: 0.07,
					 },
					 {...}
				    ]
			}
			```
        * Carts
		```
		{
		 carts: [
				 {
				  id:1,
				  session_reference_or_even_cookie: "x/ias6(/87xask1",
				  articles: [
							 {
							  id: 1,
							  pizzaId: 1234,
                                                          amount: 2,
							  name: "Pizza Magerita",
							  thumb_img: "/pizzapics/thumb/id",
							  base_price: 1.11,
							  tax: 0.19,
							  extra_ingredients: [
												  {
												   id: 3,
												   name: "Extra 1", 
												   total_price : 1,
												  },
												  {...}
												 ]
							 },
							 {...}
						   ]
				 },
				 {...}
			    ]
		}
		```
        * Order & Payment
			* Order Methods
			```
			{
			 order_methods: [
							 {
							  id:1, 
							  name: "Local Order"
							 },
							 {
							  id:2,
							  name: "Telephone Order"
							 },
							 {
							  id:3, 
							  name: "Online Order"
							 },
							 {...}
						    ]
			}
			```
			* Online Payment Methods
			```
			{
			 payment_methods: [
							   {
							    id:1, 
								name: "PayPal", 
								location: "/payment/paypal"
							   },
							   {
								id:2, 
								name: "Sofortüberweisung", 
								location: "/payment/sofortueberweisung"
							   },
							   {
							    id:1, name: "CCBill", 
								location: "/payment/ccbill"
							   },
							   {***}
							  ]
			}
			```
			* Costumers 
			```
			{
			 costumers: [
						 {
						  id: 1,
						  type: "Person",
						  email: "jane-doe@xyz.edu",
						  firstname: "Jane",
						  lastname: "Doe",
						  telephone: "(425) 123-4567",
						  address: {
									"addressCountry": "US"
									"addressLocality": "Seattle",
									"addressRegion": "WA",
									"postalCode": "98052",
									"streetAddress": "20341 Whitworth Institute 405 N. Whitworth"
								   }
						 },
						 {...}
					    ]
			}
			```
			* Payments
			```
			{
			 payments: [
						{
						 id: 1,
						 costumer_id: 1,
						 order_id: 1,
						 payment_method_id: 1,
						 date_create: "2012-04-23T18:25:43.511Z",
						 date_finalize: "2012-04-23T18:25:47.725Z",
						 status: "PAYMENT_STATUS_FINALIZED"
						},
						{***}
					   ]
			}
			```
			* Orders
			```
			{
			 orders: [
					  {
					   id: 1,
					   ostumer_id: 1,
					   payment_id: 1,
					   order_method_id: 3,
					   delivery_tour_id: 1,
					   tos_accepted: true,
					   date_create: "2012-04-23T18:25:43.511Z",
					   status: "ORDER_STATUS_PENDING",
					   articles: [
								  {
								   id: 1,
								   pizzaId: 1234,
								   name: "Pizza Magerita",
								   thumb_img: "/pizzapics/thumb/id",
								   base_price: 1.11,
								   tax_value: 0.19,
								   extra_ingredients: [
													   {
													    id: 3,
														name: "Extra 1", 
														base_price: 1,
														tax_value: 0.07,
														total_price: 1.07
													   },
													   {...}
													  ],
								   total_price: 2.39
								  },
								  {...}
								 ],
						total_price: 2.39
					  },
					  {...}
					 ]
			}
			```
* Static Data