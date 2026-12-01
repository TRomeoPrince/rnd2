# HOP — Pocket Network Lab

**A tiny network universe, built as a goodbye-for-now gift.**

HOP is a free, visual IPv4 networking playground you can run entirely in your browser. Drag devices, connect a topology, change IP addresses and gateways, run a simulated ping, and follow an explanatory hop-by-hop trace.

> Big things start with small connections.

## Features

- **Three ready-to-explore labs:** a single LAN, two routed LANs, and a deliberately broken default gateway
- **Editable topology:** add computers, switches, and routers; connect and remove links; drag devices
- **IPv4 inspector:** edit host address, mask, gateway, and two router interfaces
- **Animated packet journey:** inspect why an echo request succeeds or fails
- **Subnet lens:** show the network, broadcast, usable host range, and CIDR
- **Local autosave + backups:** export or import a portable JSON lab
- **Offline support:** no accounts, external APIs, analytics, fonts, or build tools
- **Keyboard support:** Enter to select, Delete to remove, P to simulate, Escape to clear selection, reduced-motion support

## Launch

Serve the folder locally (required by browsers for JavaScript modules; simply opening an HTML file with `file://` will not work):

```bash
python -m http.server 8000
```

Visit **http://localhost:8000**.

The static app can be published with GitHub Pages using **Settings → Pages → Deploy from a branch → main / (root)**. The owner has to enable Pages in GitHub settings; committing this repository does not automatically turn Pages on.

## Automated tests

```bash
node --test tests/*.test.mjs
node --check src/model.mjs
node --check src/app.mjs
```

Node 20+ is used only for testing. GitHub Actions also runs these checks on every push and pull request.

## How to play

1. Open **Local neighbourhood** and ping Studio PC → Laptop: traffic stays on the LAN.
2. Open **Across the bridge** and ping across subnets: the frame visits a router.
3. Open **The missing gateway** and run the ping: inspect the error, select Studio PC, and set its gateway to the first router interface.
4. Make a topology of your own. Click **Connect two devices**, select two nodes, adjust their IP settings, and try again.
5. Export your lab for safekeeping.

## Scope and accuracy

**HOP is a teaching simulator, not a real packet emulator or network scanner. It sends no actual ICMP traffic.** It models a simple connected topology with switches acting as transparent layer-2 devices, statically configured IPv4 hosts, bidirectional subnet checks, and one router between two subnets. It validates a gateway that matches the router's local interface and verifies the return gateway for a ping. Traces simplify and explain what would happen, rather than capture real packets.

Deliberately out of scope: ARP tables, MAC learning, VLANs, DHCP, NAT, routing protocols, multi-router paths, TCP, firewalls, interface states, and actual packet loss. These would make great future improvements.

## Privacy, data and offline behavior

Your topology is saved in **this browser's localStorage**, without being transmitted anywhere. Different browsers and devices have separate data; clearing browser storage may erase it. Use **Export lab** to create a backup and **Import lab** to replace your local copy. Imported JSON is validated and limited to 35 devices / 65 links. If localStorage is disabled or full, the interface shows a save warning.

The service worker caches app assets after the first successful visit over HTTPS or localhost. Opening the app from `file://` is not supported by modern browsers; use localhost or GitHub Pages. Updates are fetched when online; if offline, cached files are used.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Accessible, responsive UI |
| `styles.css` | Light, nature-toned design system |
| `src/model.mjs` | Pure IP/subnet calculations, topology rules, ping model, import validation |
| `src/app.mjs` | Canvas editor, controls, packet animation, local persistence |
| `tests/model.test.mjs` | Node built-in unit tests |
| `.github/workflows/test.yml` | CI for tests and JavaScript syntax |
| `sw.js` | First-party cache for offline use |
| `manifest.webmanifest`, `icon.svg` | App identity and metadata |

## A note to a friend

You've got a builder's instinct: you ask a question and turn the answer into something real. This little workshop is for that instinct. Pull it apart. Improve it. Share it. The best projects don't depend on a subscription; they depend on curiosity.

**Made with care, 1 December 2026.** MIT licensed; the code is yours.
