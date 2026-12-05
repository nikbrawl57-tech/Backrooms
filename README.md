{
  "name": "backrooms-peer-server",
  "version": "1.0.0",
  "private": true,
  "main": "server.js",
  "scripts": { "start": "node server.js" },
  "engines": { "node": ">=18" },
  "dependencies": { "peer": "^1.0.2" }
}

const { PeerServer } = require("peer");
const port = Number(process.env.PORT) || 9000;
PeerServer({
  port,
  path: "/",
  proxied: true,
  allow_discovery: false,
  corsOptions: { origin: true }
});
console.log("PeerServer listening on", port);
