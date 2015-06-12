
For a given SYMBOL name, get the list of currently available contracts.

*Send*  
```
{ contracts_for: SYMBOL }
```
where SYMBOL is the short symbol name.

*Receive*  
```
{ contracts_for: available: [ S1: DEF, S2: DEF, .. ], close: CLOSE_TIME, open: OPEN_TIME, hit_count: HIT_COUNT }
```
where

- DEF is an object with fields describing an available contract and giving its specific current duration and barrier limits.  Example:
```
{ barrier_category: "euro_atm", barriers: 0, contract_category: "callput",
  contract_category_display: "Up/Down", contract_display: "higher", contract_type: "CALL",
  exchange_name: "FOREX", expiry_type: "daily", market: "forex",
  max_contract_duration: "365d", min_contract_duration: "1d", 
  sentiment: "up", start_type: "spot", submarket: "major_pairs", 
  underlying_symbol: "frxGBPAUD"}
```
- CLOSE_TIME is that symbol's next market-close time as an epoch value
- OPEN_TIME is that symbol's next market-open time as an epoch value
- HIT_COUNT is the count of contracts available (i.e. the length of the 'available' array).

*Example*
```
ws.send(JSON.stringify({"contracts_for": "GBP/AUD"}));
```
