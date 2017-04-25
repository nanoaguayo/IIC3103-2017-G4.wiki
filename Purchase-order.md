# Purchase order

How to make requests associated with the purchase orders of the API

### Get purchase order details

get '/purchase_orders/:id'

### Create new purchase order

put '/purchase_orders'

params= {
* channel: ftp, b2p or b2b
* supplier: Who must supply the items
* client: Buyer
* sku: Product to buy
* quantity: How much do the client needs to buy
* unitPrice: Price accorded per item
* deadline: Date to deliver
* notes (optinal): More info about the request 
}

### Mark purchase order as accepted (:id)

patch '/purchase_orders/:id/accepted'

### Reject purchase order (:id)

patch '/purchase_orders/:id/rejected'

### Cancel purchase order (:id)

delete '/purchase_orders/:id'