
For a given SYMBOL name, receive a continuous stream of spot price updates.

*Send*  
```
{ ticks: SYMBOL }

where SYMBOL is the short symbol name.
```
*Receive*  

The stream message will contain an epoch value and a quote value, showing latest spot price for the requested symbol.  These update messages will arrive with a frequency of up to one second.  Example:
```
{
  epoch: 1434046444,
  id: "dde3ec8bb106cbf9ddd12f968d6f64a3",
  quote: "745.75",
  ticks: "frxXPDUSD"
}
```
The id field here is a stream id that can be used to cancel this stream using the [[Cancel An Incoming Stream]] reqeust.

*Example*
```
ws.send(JSON.stringify({"ticks": "R_100"}));
```
