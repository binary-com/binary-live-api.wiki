
The WebSocket Javascript object interface is available in most modern browsers.

Currently, the url to open is "wss://ws.binary.com".
Authentication will be performed automatically via the browser session that the user already has with binary.com.  
The same session cookie that validates the user there, will be recognised by this websockets service.

There are several useful references for this object such as [here](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) .

So, this will open a WebSocket:
```
var ws = new WebSocket('wss://ws.binary.com');
```
All the examples in this Wiki assume that a ws object like this has been opened.