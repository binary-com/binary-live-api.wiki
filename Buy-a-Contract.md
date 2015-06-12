Buy a Contract identified from a previous [[Get Price]] call.  The update stream for this contract proposal will be automatically cancelled.

*Send*  
```
{
  buy: ID,
  price: PRICE
}
```
Where  
- ID is the id received from a [[Get Price]] call  
- PRICE is the price being offered for this contract.  This should normally match the last offered price, or it can be 0 or missing, which means "buy at market".  In fact all purchases are "at market", hence if this value is supplied, and the market price has reduced, the purchase will be made at the lower price.  It will be rejected with an error message if the market price has moved up.  So this field allows the buyer to nominate a maximum price to their purchase.  

*Receive*  

A message with transaction results is received.  An example:
```
{
  balance_after: "3853.5200",
  buy: "04802d3982343118d2f80ef0065def6c",
  buy_price: "5.67",
  fmb_id: "3973987168",
  purchase_time: 1434125042,
  start_time: 1434125042,
  trx_id: "7802331968"
}
```
Where
-  balance_after is the new account balance after completion of the purchase.  
-  buy_price is the actual effected purchase price.
-  fmb_id is a binary.com internal contract identifier.
-  trx_id is a binary.com internal transaction identifier.
-  start_time is an epoch value showing the expected start time of the contract.
-  purchase_time is an epoch value showing the transaction purchase time.

*Example*
```
ws.send(JSON.stringify({"buy": "e3604eb75c33a598f4981ceda5fb94dd"}));
```