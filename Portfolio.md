Receive information about my current portfolio, and receive regular pricing updates for each entry

*Send*  
```
{ portfolio: 1 }
```
*Receive*  

For each portfolio entry, (i.e. an open contract), an initial message will provide information about that contract.  Example:
```
{
  ask_price: "1040.02", batch_count: 6, batch_index: 2, bid_price: "965.43", buy_price: "1454.11", 
  contract_type: "PUT", currency: "USD", date_start: 1432665003, expiry_time: 1461963600, 
  fmb_id: "3789083468", id: "8ece5e8cc17282db12c901c58830db94",
  longcode: "USD 2,976.00 payout if EUR/USD is strictly lower than 1.10500 at close on 2016-04-29.",
  payout: "2976", purchase_time: 1432665003, 
  spot: "1.12329", spot_time: "1434044307", symbol: "frxEURUSD"
}
```
The id here is a handle that identifies this contract.  From this point in time on, update messages identified by this handle will arrive, to update any of the pricing information in that contract.  This is how a front-end can monitor in real time the spot price of the symbol and the "sell price" that allows the trader to sell back the contract.  
An example of such an update message is:
```
{ 
 id: "0439972e0068102a50d13e5a1a067898",
 ask_price: "100.00", bid_price: "71.94",
 spot: "2.00426", spot_time: "1434044307"
}
```
To cancel this stream, use the [[Cancel an Incoming Stream]] call.  

Also after the initial entries have been received, (even if there were zero of these), a final "portfolio_stats" message is received, example:
```
{ portfolio_stats: batch_count: 6, number_of_sold_bets: 1 }
```
This shows the total number of portfolio entries that were sent, and it also gives the number of contracts that are no longer in the portfolio because it was possible to settle them immediately on this call.

*Example*
```
ws.send(JSON.stringify({portfolio: 1}));
```