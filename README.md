# Network Topology Simulation

An interactive 3D visualization of network topologies — from fully distributed to centralized — showing how nodes connect, packets route, and structure emerges across different network architectures. Built as a companion piece to the essay *Neural Media Literacy* by Jesse Seegers, published in [CODE magazine issue 04](https://code-magazine.net/archive/neural-media-literacy).

**[View the live simulation](https://network-topology-sim.spatialculturesthinkingpartner.com/)**

## What It Shows

The simulation visualizes core network topology concepts in real time:

- **Three topology modes** — a continuous slider morphs the network between distributed, decentralized, and centralized structures
- **Dynamic nodes** — nodes spawn, live, and expire with configurable lifespans, maintaining a target population
- **Packet routing** — colored packets travel along connections between nodes, visualizing data flow through the network
- **Hub nodes** — certain nodes emerge as hubs with stronger connections, especially in decentralized and centralized modes
- **Live statistics** — FPS, active node count, and packet count update in real time

## Interactive Controls

| Parameter | What it controls |
|-----------|-----------------|
| Topology | Continuous blend between distributed, decentralized, and centralized network structures |
| Global Speed | Overall simulation speed multiplier |
| Node Count | Target number of active nodes in the network |
| Node Lifespan | How long each node persists before expiring |
| Packet Count | Number of data packets traveling through the network |
| Packet Speed | How fast packets move along connections |
| Glow Intensity | Visual intensity of the packet glow effect |
| Connection Opacity | Visibility of the lines connecting nodes |
| Node Size | Visual scale of network nodes |

## Built With

- [Babylon.js](https://www.babylonjs.com/) — 3D rendering engine
- All typography set in [DM Mono](https://fonts.google.com/specimen/DM+Mono)

## Credits

Created by Jesse Seegers, [Spatial Cultures Thinking Partner](https://www.spacu.lt). Thanks to Editor in Chief Marie Berger, Managing Editor Natalie Mariko. Special thanks to Patricia Bondesson Kavanagh.

Built with Claude Sonnet/Opus 3.7-4.6 and Gemini 2-3.

## License

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

You are free to share and adapt this work for non-commercial purposes, with appropriate credit to the author.
