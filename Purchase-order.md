# Purchase order

How to make requests associated with the purchase orders of the API

### Get purchase order details

get '/purchase_orders/:id'

### Create new purchase order

put '/purchase_orders/:id'

params= {
* payment_method: How it is going to be paid the order
* payment_option: More information about the payment (credit information for example)

}

### Mark purchase order as accepted (:id)

patch '/purchase_orders/:id/accepted'

### Reject purchase order (:id)

patch '/purchase_orders/:id/rejected'

### Cancel purchase order (:id)

delete '/purchase_orders/:id'