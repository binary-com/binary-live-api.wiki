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
*Example*
```
ws.send(JSON.stringify({"forget": "045dee728d91cd60f9315318fc8e4239"}));
```

