## Data Transmission

All movement of data in both directions is done with structured JSON-encoded data.  This means that all field name identifiers, and most field values, will be double-quoted.

In the formal call definitions in document we'll usually leave off the double-quotes.  But you might want to cut-and-paste some of the examples.. so we'll leave them in. :)

## Protocol

- [Cancel an Incoming Stream](#https://github.com/binary-com/binary-live-api/wiki/Cancel-an-Incoming-Stream)  
- [Get List of Active Symbols](#get-list-of-active-symbols)  

___
### Cancel an Incoming Stream
Immediately cancel the real-time stream of messages with id ID.

*Send*  
```
{ forget: ID }
```
*Receive*  
```
(there is no response to this message)
```
eg
```
{
  "forget": "32cffb874ad34cc2e9e3b73d733ec38f"
}
```

___
### Get List of Active Symbols
Retrieve a single object containing all symbol definitions, keyed BY "display_name" (the user-facing symbol title) or "symbol" (the internal symbol code).

*Send*  
```
{ active_symbols: BY }
```
*Receive*  
```
{ active_symbols: { S1: DEF, S2: DEF, .. } }

where each DEF is an object with these fields

{ display_name: "AT&T", exchange_is_open: 1, exchange_name: "NASDAQ",
intraday_interval_minutes: 5, is_trading_suspended: 0, pip: "0.01",
quoted_currency_symbol: "USD",
spot: "35.60", spot_age: 60380049, spot_time: "1373399998",
symbol: "USATNT", symbol_type: "individualstock" }
```
eg
```
{
  "active_symbols": "display_name"
}
```





