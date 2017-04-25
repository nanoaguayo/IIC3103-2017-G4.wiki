# Invoice

Here are the calls for some requests associated with the invoices:

## Send new invoice from a purchase order (associated with :id)
PUT /invoices/:id

## Accept invoice
PATCH /invoices/:id/accepted

## Reject invoice
PATCH /invoices/:id/rejected

## Inform invoice as delivered
PATCH /invoices/:id/delivered

## Mark invoice as paid
PATCH /invoices/:id/paid 