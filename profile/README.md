<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
  <img src="logo-light.svg" alt="Peerweave" width="360">
</picture>

**Composable browser WebRTC for TypeScript.** Native peer primitives, owned media capture and
managed one-to-one calls. Use only the layer you need, with your own interface, signaling and hosting.

| Package | What it does |
| --- | --- |
| [`peer`](https://github.com/peerweavejs/peerweave/tree/main/packages/peer) | Negotiates native WebRTC connections, tracks and data channels |
| [`media`](https://github.com/peerweavejs/peerweave/tree/main/packages/media) | Captures camera, microphone and screen, and releases them cleanly |
| [`call`](https://github.com/peerweavejs/peerweave/tree/main/packages/call) | Manages a one-to-one call, including connection recovery |
| [`signaling-websocket`](https://github.com/peerweavejs/peerweave/tree/main/packages/signaling-websocket) | Optional WebSocket signaling |

**Start here**

- [peerweave](https://github.com/peerweavejs/peerweave): the packages and a one-page demo
- [peerweave-deployment-example](https://github.com/peerweavejs/peerweave-deployment-example): a
  self-hosted app with authenticated signaling and TURN, deployed with Docker Compose

The packages are an MIT-licensed preview and are not on npm yet. Clone the framework repository to try them.
