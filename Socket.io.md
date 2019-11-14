## Websocket 리서치 (기존 TCP와의 차이에 집중)
[Websocket 리서치](https://github.com/connect-foundation/2019-01/wiki/websocket-%EB%A6%AC%EC%84%9C%EC%B9%98(-vs-pure-TCP))

## socket.io 알아보기
[socket.io 정리](https://github.com/connect-foundation/2019-01/wiki/Socket.io-%EC%A0%95%EB%A6%AC)

## long polling
-  socket.io는 먼저 long polling 방식으로 client와 server를 연결하고, 가능할 때 Websocket 연결 요청을 한다. socket.io를 사용할 때 transport 옵션으로 "websocket"을 사용하면, 실패했을 때 long polling으로 연결을 유지하지도 않는다.
  - 참고 : https://socket.io/docs/server-api/

## socket.io 채팅 실습

### 참고
-  https://github.com/socketio/chat-example/blob/master/index.html
-  https://socket.io/get-started/chat/
-  https://poiemaweb.com/nodejs-socketio