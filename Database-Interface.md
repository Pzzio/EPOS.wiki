## Disclaimer
* Also optional: setter functions that will modify existing entries setterFunc(id, json:data)
* **If optional functions were not fully implemented, please create static data inside the json files instead.....**

***

* File 1. Articles & Ingredients
* File 2. Orders & Payments & Customers & System config


# Interface calls

### Get
***
* getArticle(id) #resolve keys to values
* getAllArticles() 
* getRawArticle(id) 
* getIngredient(id)
* getOrderMethods()
* getGetPaymentMethods()
* getCustomer(id)
* getPayment(id)
* getOrder(id)
* getTax(id)


### Insert
***
* insertCustomer(json:costumer_data_model)
* insertPayment(json:payment_data_model)
* insertOrder(json:order_data_model)

(optinal)
* insertArticle(json:article_data_model)
* insertIngredient(json:ingredient_data_model)
* insertOrderMethods(json:order_data_model)
* insertPaymentMethods(json:paymentmethod_data_model)
* insertTax(json:tax_datga_model)


### Remove
***
* removeCustomer(id)
* removePayment(id)
* removeOrder(id)

(optinal)
* removeArticle(id)
* removeIngredient(id)
* removeOrderMethods(id)
* removePaymentMethods(id)
* removeTax(id)


