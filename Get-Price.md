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
   barrier: 'SnP', // for "Higher/Lower" contracts, a spot offset value where n is the number of pips offset, positive or negative
   barrier2: 'SnP' // this is the low-barrier for double-barrier contracts such as "Stays Between"
   date_start:   EPOCH    // this is the start-time as an epoch value; required for start-later contracts
}
```
*Receive*  

