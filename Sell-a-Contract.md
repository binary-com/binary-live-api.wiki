Sell a Contract as identified from a previous [[Portfolio]] call.  The update-stream for this contract will be automatically cancelled.

*Send*  
```
{
  sell: ID,
  price: PRICE
}
```
Where  
- ID is the id received from the [[Portfolio]] call  
- PRICE is the price being offered to sell this contract.  This should normally match the last bidded price seen in Portfolio updates, or it can be 0 or missing, which means "sell at market".  In fact all sales are "at market", hence if this value is supplied, and the market price for sell-back of the given contract has gone up, the sale will be made at the higher price.  It will be rejected with an error message if the market price has moved down.  So this field allows the buyer to nominate a minimum expected price for the sale.

*Receive*  

A message with transaction results is received.  An example:
```
{
  balance_after: "3853.5200",
  fmb_id: "3973987168",
  sell: "04802d3982343118d2f80ef0065def6c",
  sold_for: "5.67",
  trx_id: "7802331968"
}
```
Where
-  balance_after is the new account balance after completion of the sale.  
-  sold_for is the actual effected sale price.
-  fmb_id is the binary.com internal contract identifier for the sold contract.
-  trx_id is a binary.com internal transaction identifier for the sale transaction.

*Example*
```
ws.send(JSON.stringify({"sell": "045dee728d91cd60f9315318fc8e4239"}));
```
