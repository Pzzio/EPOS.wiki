* Client Class
    * [GET] Start Page Loader `/`
    * [GET] List All Articles `/articles`
    * [GET] Specific Article `/article/id`
    * [GET] List Possible Extra Ingredients `/article/id/ingredients`
    * [GET]/[Update] Current Cart `/cart`
    * [POST] Add Item to Current Cart `/cart/addItem`
    * [DELETE]  Remove Item from Current Cart `/cart/removeItem`
    * [POST] Discard Current Cart `/cart/discard`
    * [POST] Checkout Cart `/cart/checkout`
    * [GET]/[POST] Shipping Formular `/shipping`
    * [POST] Cancel Shipping `/shipping/cancel`
    * [GET] Payment Methods `/payment/methods`
    * [POST] Payment Process `/payment`

Possible webhooks for async payment process to 3rd pt. services has to be implemented.vices has to be implemented.