Get latest quote for a specific contract proposal

*Send*  

The send message contains sufficient information for a proposed contract to be priced.  This example for a start-now contract shows the minimum required fields:
```
{
   proposal: 1,              // required
   amount_val: 10,           // proposed payout or stake value
   basis: "payout",          // indicate whether amount_val is 'payout' or 'stake'
   contract_type: "CALL",    // a valid contract-type
   currency: "USD",          // this can only be the account-holder's currency
   duration: "900",          // duration quantity
   duration_unit: "s",       // duration unit is s (seconds), d (days), t (ticks)
   symbol: "R_100"           // symbol code
}
```
Other contract types may require additional fields to be supplied.  These are:
```
{
   /* ... as above plus */
   barrier: 'SnP', // for "Higher/Lower" contracts, a spot offset value where n is the number of pips offset, positive or negative
   barrier2: 'SnP' // this is the low-barrier for double-barrier contracts such as "Stays Between"
   date_start:   EPOCH    // this is the start-time as an epoch value; required for start-later contracts
}
```

*Receive*

An immediate return message will echo back the proposal fields and will provide sufficient information to describe and price the proposed contract.  For example:
```
{
  /* proposal fields as above, plus */
  ask_price: "5.14",
  id: "76c7ff959cb2043c8447ed04df82b8ee",
  longcode: "USD 10.00 payout if Random 100 Index is strictly higher than entry spot at 15 minutes after contract start time.",
  spot: "6497.63",
  spot_time: "1434123496"
}
```
The id here is a server-generated stream identifier for this new contract proposal.  This id will be needed in an actual purchase call (see [[Buy a Contract]]).  From this point on, a stream of update messages will arrive in real time, at a frequency of up to 1 per second.   An update message will contain the id and a subset of the initial fields, and so it looks like this example:
```
{
  id: "76c7ff959cb2043c8447ed04df82b8ee",  
  ask_price: "5.14",
  spot: "6497.68",
  spot_time: "1434123498",
  /* .. others as above */
}
```
*Example*
```
   var proposal = {
     proposal: 1,
     amount_val: 10,
     basis: "payout",
     contract_type: "CALL",
     currency: "USD",
     duration: "900",
     duration_unit: "s",
     symbol: "R_100"
   };
   ws.send(JSON.Stringify(proposal));
```
