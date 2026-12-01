# Chatsoul — Socket.IO Chat Experiment

A small real-time chat project using an Express HTTP server and Socket.IO.

## Request and message flow

1. Express serves [index.html](index.html) and files from [public](public).
2. The browser connects with Socket.IO.
3. The server receives a `message` event and broadcasts it to the other connected clients.

The server is in [index.js](index.js); the browser script is in [public/client.js](public/client.js).

## Run locally

~~~sh
git clone https://github.com/Anant23452/Chating-App.git
cd Chating-App
npm ci
node index.js
~~~

Use the port printed by the server. Open two browser windows to try message exchange. There is no npm start script in the current manifest.

## Scope and next work

This is a public-room chat experiment. Accounts, persistent history, private rooms, authorization, moderation, and delivery guarantees are not implemented. Do not treat a display name as verified identity.

Next: validate message size/content, add connection/error states, and test message routing before introducing authenticated rooms. No automated test suite is included.
