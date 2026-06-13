# Internet Traffic: The Backbone

![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Live-ff4326?style=for-the-badge&logo=github&logoColor=white)

A live 3D "data highway" that visualizes internet traffic as packets streaming down the
backbone. Each streak is a packet, colored by protocol and sized by payload, with a
tcpdump-style capture feed scrolling alongside it. Inbound traffic rushes toward you,
outbound runs off into the network.

**Live:** https://akshobyaraoswe.github.io/internet-traffic/

![demo](assets/demo.png)

> Note: the traffic is a **simulation**, not a real packet capture. The packets, IP
> addresses, ports, and the capture feed are procedurally generated to mirror a realistic
> protocol mix. Nothing is sniffed from your machine or network.

## How it works

It is one self-contained `index.html`: a Three.js/WebGL scene behind an HTML/CSS HUD, no
build step and no backend.

### The road (3D scene)
- A perspective camera sits low on a dark road that recedes to a glowing horizon bar, with
  scene fog fading the far distance.
- The road surface is a single plane with a tiled grid texture; its texture offset is
  scrolled every frame, which is what gives the sense of speeding forward.
- Faint edge rails and a center divider frame the lanes. The whole scene is rendered through
  an `UnrealBloomPass`, so bright packets bloom into a neon glow.

### The packets
- 160 small box meshes are pooled once and recycled forever (no per-packet allocation, so it
  stays smooth). Each rides one of eight lanes: four inbound (toward the camera) and four
  outbound (into the distance).
- When a packet passes the camera or reaches the horizon, it respawns at the other end with a
  fresh protocol, lane, size, and speed.

### The protocol model (what makes it believable)
Every packet draws a protocol from a weighted table, which sets its color, its port, and its
payload size range:

| Protocol | Port | Weight | Payload | Color |
| --- | --- | --- | --- | --- |
| HTTPS | 443 | 34 | 120 to 1480 B | red |
| QUIC | 443/udp | 24 | 120 to 1392 B | orange |
| DNS | 53 | 12 | 64 to 180 B | teal |
| TCP | ephemeral | 12 | 40 to 1460 B | green |
| TLS | 993 | 10 | 120 to 1480 B | yellow |
| SSH | 22 | 4 | 80 to 512 B | blue |
| HTTP | 80 | 4 | 200 to 1460 B | purple |

- **Payload drives streak length:** a 64-byte DNS query is a short blip; a 1480-byte HTTPS
  segment is a long streak. The lanes look like varied data, not identical cars.
- **Bursty flows:** instead of uniform random spacing, packets arrive in short same-protocol
  bursts (2 to 8 in a row), the way a real connection sends several segments back to back.

### The live capture feed
Each time a packet respawns it writes a line to the on-screen capture feed, formatted like
`tcpdump`:

```
00:21:43  10.4.21.9:54877 -> 142.250.72.14:443   HTTPS 1392B
```

- Local addresses come from private ranges (`10.x`, `192.168.x`, `172.16-31.x`).
- Remote addresses come from real public blocks labeled by owner (Google `142.250`,
  Cloudflare `104.16`, Fastly `151.101`, Akamai, Meta, AWS, Azure, Netflix, GitHub).
- The destination port matches the packet's protocol; the source port is ephemeral. Inbound
  packets show remote to local, outbound show local to remote.

### The telemetry HUD
Packets-per-second is counted from respawns each second; throughput (Gb/s) is derived from
it; a captured-packet counter eases up to its real value. The protocol legend, the
`AS13335 <-> AS15169` peering label, and the UTC clock round out the network-monitor look.

## Tech stack

- **Three.js** (WebGL) for the scene, loaded as an ES module via import map
- **UnrealBloomPass** (Three.js postprocessing) for the neon glow
- **Vanilla HTML, CSS, JavaScript** for the HUD and the capture feed, no framework, no build
- Fonts: Syne (display) and Space Mono (mono)

## Run it locally

It is fully static, so any static server works:

```bash
python3 -m http.server 8100      # then open http://localhost:8100
```

(It needs an internet connection to pull Three.js and the fonts from their CDNs.)

## Controls and tuning

The visual knobs live at the top of the module script in `index.html`:

- `COUNT` (number of packets in transit)
- `PROTO` (the protocol table: weights, ports, sizes, colors)
- packet `speed` range and `FAR` (road length)
- `UnrealBloomPass` strength and radius for the glow

## Structure

```
index.html        # the whole thing: scene, packets, capture feed, HUD
assets/demo.png   # screenshot
```
