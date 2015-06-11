
Retrieve a hierarchical tree structure of all current Contract offerings.

*Send*  
```
{ offerings: 1 }
```
*Receive*  
```
{ offerings: hit_count: HIT_COUNT, offerings: OFFERINGS, selectors: SELECTORS }

where
  HIT_COUNT is the total number of contract offerings currently available
  OFFERINGS is described below.
  SELECTORS is described below.
```
The OFFERINGS structure is a hierarchy of Market -> SubMarket -> Symbol -> ContractCategory -> Contract Type.  At each node is a node identifier, and an array named "available" which lists the entries at the next lower level.

The SELECTORS structure is a summary of the frequency of all contract parameters appearing in the output.  This is useful information if the front-end is building further drill-down filters on the offerings tree.

*Example*
```
ws.send(JSON.stringify({"offerings": 1}));
```
The output is large.  We have trimmed the example output below to just those offerings relevant to the Brazlian Index.
```
"offerings": {
  "hit_count": 4,
  "offerings":  [
     {
      "market": "Indices",
      "available":  [
         {
          "submarket": "Americas",
          "available":  [
             {
              "symbol": "IBOV",
              "symbol_display": "Brazilian Index",
              "available":  [
                 {
                  "contract_category": "callput",
                  "available":  [
                     {
                      "contract_display": "Higher",
                      "min_contract_duration": "1d",
                      "max_contract_duration": "365d",
                      "sentiment": "Up",
                      "barrier_category": "euro_atm",
                      "start_type": "Spot",
                      "expiry_type": "Daily",
                      "contract_type": "CALL"
                    },
                     {
                      "contract_display": "Lower",
                      "min_contract_duration": "1d",
                      "max_contract_duration": "365d",
                      "sentiment": "Down",
                      "barrier_category": "euro_atm",
                      "start_type": "Spot",
                      "expiry_type": "Daily",
                      "contract_type": "PUT"
                    },
                     {
                      "contract_display": "Higher",
                      "min_contract_duration": "5m",
                      "max_contract_duration": "1d",
                      "sentiment": "Up",
                      "barrier_category": "euro_atm",
                      "start_type": "Forward",
                      "expiry_type": "Intraday",
                      "contract_type": "CALL"
                    },
                     {
                      "contract_display": "Lower",
                      "min_contract_duration": "5m",
                      "max_contract_duration": "1d",
                      "sentiment": "Down",
                      "barrier_category": "euro_atm",
                      "start_type": "Forward",
                      "expiry_type": "Intraday",
                      "contract_type": "PUT"
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ],
  "selectors":  {
    "market":  {
      "Indices": 4
    },
    "contract_display":  {
      "Lower": 2,
      "Higher": 2
    },
    "sbm_hierarchy":  {
      "Indices":  {
        "Americas": 4
      }
    },
    "max_contract_duration":  {
      "1d": 2,
      "365d": 2
    },
    "payout_limit":  {
      "(n/a)": 4
    },
    "barrier_category":  {
      "euro_atm": 4
    },
    "ct_hierarchy":  {
      "callput":  {
        "Lower": 2,
        "Higher": 2
      }
    },
    "submarket":  {
      "Americas": 4
    },
    "exchange_name":  {
      "BOVESPA": 4
    },
    "max_historical_pricer_duration":  {
      "(n/a)": 4
    },
    "contract_type":  {
      "CALL": 2,
      "PUT": 2
    },
    "min_contract_duration":  {
      "5m": 2,
      "1d": 2
    },
    "sentiment":  {
      "Up": 2,
      "Down": 2
    },
    "contract_category":  {
      "callput": 4
    },
    "start_type":  {
      "Spot": 2,
      "Forward": 2
    },
    "expiry_type":  {
      "Intraday": 2,
      "Daily": 2
    },
    "underlying_symbol":  {
      "IBOV": 4
    },
    "sym_hierarchy":  {
      "Indices - Americas":  {
        "Brazilian Index": 4
      }
    },
    "min_historical_pricer_duration":  {
      "(n/a)": 4
    }
  }
}
```
