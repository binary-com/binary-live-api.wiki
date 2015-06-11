
Retrieve a single object containing all symbol definitions, keyed BY "display_name" (the user-facing symbol title) or "symbol" (the internal symbol code).

*Send*  
```
{ active_symbols: BY }

where BY is 'display_name' or 'symbol'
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
*Example*
```
ws.send(JSON.stringify({"active_symbols": "display_name"}));
```
