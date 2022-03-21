This is the documentation page.

## API documentation

```
Bold text denotes text that will be entered as-is, italics denote arguments that will be replaced by a value. Optional arguments are surrounded by square brackets ([]).

ADD PRODUCT "PRODUCT NAME" SKU
This command adds a new product to our product catalog.
We can have products with the same names but not the same SKU.
"PRODUCT NAME" - STRING (Do not store the enclosing quotes they are there for us to be able to pass in space seperated product names.
SKU - Unique Identifier.


ADD WAREHOUSE WAREHOUSE# [STOCK_LIMIT]
Creates a new warehouse where we can stock products.
We assume that our warehouses can store infinitely many products if an optional stock limit argument is not specified.
WAREHOUSE# - INTEGER
STOCK_LIMIT - Optional, INTEGER

STOCK SKU WAREHOUSE# QTY
Stocks QTY amount of product with SKU in WAREHOUSE# warehouse.
SKU - Unique Identifier, must be a valid sku (is in product catalog).
Warehouse# - INTEGER, must be a valid warehouse number
QTY - Integer
If a store has a stock limit that will be exceeded by this shipment, ship enough product so that the Stock Limit is fulfilled.

UNSTOCK SKU WAREHOUSE# QTY
Unstocks QTY amount of product with SKU in WAREHOUSE# warehouse.
SKU - Unique Identifier, must be a valid sku (is in product catalog).
Warehouse# - INTEGER, must be a valid warehouse number
QTY - Integer
If a store has a stock that will go below 0 for this shipment only unstock enough products so stock stays at 0.

LIST PRODUCTS
List all products in the product catalog.

LIST WAREHOUSES
List all warehouses.

LIST WAREHOUSE WAREHOUSE#*
List information about the warehouse with the given warehouse# along with a listing of all products stocked in the warehouse.
```

## Notes

* Command log history is saved to file named "history.log". Currently, the filename is hard coded but can be changed with just a simple modification in the file commandHandler.js line 4.

* The database is currently stored in memory and will not be saved when the program is ended. However, this can be modified easily to store the data in a file so that data persists between different runs.
