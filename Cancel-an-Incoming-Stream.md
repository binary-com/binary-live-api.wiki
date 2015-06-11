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
