
The WebSocket Javascript object interface is available in most modern browsers.

The binary.com websockets service is at this URL:

> wss://ws.binary.com/websockets/contracts

There are several useful references for this object such as [here](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) .

Authentication will be performed automatically via the browser session that the user already has with binary.com.  
The same session cookie that validates the user there, will be recognised by this websockets service.

If you are writing an application as a third-party developer, ask your end-user to first log on to binary.com using their normal credentials.  While this session is held valid via the session cookies in their browser, the websockets calls in your application will authenticate.

So, this will open a WebSocket:
```
var ws = new WebSocket('wss://ws.binary.com/websockets/contracts');
```
All the examples in this Wiki assume that a websocket object named 'ws' has already been opened.
