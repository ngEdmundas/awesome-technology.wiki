# Real-time

* [Design for Realtime](https://medium.com/data-in-motion/design-for-realtime-4574ee461481)
  - User experience principles for realtime and reactive systems

***

### WebSockets
* [Awesome WebSockets](https://github.com/facundofarias/awesome-websockets)
* [Bootstrapping WebSockets with HTTP/2](http://httpwg.org/http-extensions/draft-ietf-httpbis-h2-websockets.html) HTTP Working Group Internet-Draft
* [socket.io](https://socket.io/)
* [ws: a Node.js WebSocket library](https://github.com/websockets/ws)
* [deepstream server](https://deepstreamhub.com/open-source/?io)
  - deepstream is a powerful websocket server that syncs realtime data between browsers, smartphones, backends and the IoT
* [Async-IO](http://async-io.org/)
  - [Atmosphere](https://github.com/Atmosphere/atmosphere) - Realtime Client Server Framework for the JVM, supporting WebSockets with Cross-Browser Fallbacks
    + [Nettosphere](http://atmosphere.github.io/nettosphere/) - A Java WebSocket/HTTP server based on the Atmosphere and Netty Framework
    + [Vertosphere](https://github.com/Atmosphere/atmosphere-vertx): A Java WebSocket and HTTP server powered by the Atmosphere Framework and the Vert.x Framework
  -[wAsync: A WebSockets/HTTP Client Library for Asynchronous Communication](https://github.com/Atmosphere/wasync)

***

### Server sent events
* [HTML Living Standard: 9.2 Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
* [Stream Updates with Server-Sent Events](https://www.html5rocks.com/en/tutorials/eventsource/basics/) by Eric Bidelman, November 30th, 2010
* [Server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
  - [Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
* [Using SSE Instead Of WebSockets For Unidirectional Data Flow Over HTTP/2](https://www.smashingmagazine.com/2018/02/sse-websockets-data-flow-http2/)
* [How JavaScript works: Deep dive into WebSockets and HTTP/2 with SSE + how to pick the right path](https://blog.sessionstack.com/how-javascript-works-deep-dive-into-websockets-and-http-2-with-sse-how-to-pick-the-right-path-584e6b8e3bf7)
* [HTML5 and Server-Sent Events](http://dsheiko.com/weblog/html5-and-server-sent-events)

***

### HTTP/2 Server Push
* [A Comprehensive Guide To HTTP/2 Server Push](https://www.smashingmagazine.com/2017/04/guide-http2-server-push/)
* [Our journey from WebSockets to HTTP/2](https://building.lang.ai/our-journey-from-websockets-to-http-2-4d069c54effd)
* [Why HTTP/2 isn’t the answer](https://medium.com/@whale_eat_squid/why-http-2-isnt-the-answer-35ba28ad8dc3)

***

### Server scalability
* [Survival guide: Many websocket connections](http://blog.spoonx.nl/survival-guide-many-websocket-connections/)
* [600k concurrent websocket connections on AWS using Node.js](https://blog.jayway.com/2015/04/13/600k-concurrent-websocket-connections-on-aws-using-node-js/)
* [The Road to 2 Million Websocket Connections in Phoenix](http://phoenixframework.org/blog/the-road-to-2-million-websocket-connections)
* [Is there a limit (practical or otherwise) to the number of web sockets a page opens?](https://stackoverflow.com/questions/26003756/is-there-a-limit-practical-or-otherwise-to-the-number-of-web-sockets-a-page-op)
* [Building Scalable Real-Time Internet Technology](https://mrotaru.wordpress.com/2013/06/20/12-million-concurrent-connections-with-migratorydata-websocket-server/)
  - [Scaling to 12 Million Concurrent Connections: How MigratoryData Did It](https://mrotaru.wordpress.com/2013/10/10/scaling-to-12-million-concurrent-connections-how-migratorydata-did-it/)
* [REST HTTP vs Websockets: A performance comparison](https://github.com/daffl/websocket-vs-http)