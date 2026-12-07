# SPECTRA·LAB

A browser-based DWDM network simulator for learning how optical transport networks are built, how they fail, and how a NOC finds the fault.

**Live:** https://jpmorgan99.github.io/

Everything is in one self-contained `index.html`. There is nothing to install and no server component.

## What it is

A fictional carrier network you can inspect, break and repair:

- **Six metros**: five on the mainland, each a four-site ROADM ring with ten customer sites, and a small island metro reached by two diverse subsea cables.
- **Eight long-haul routes** along highways and rail lines, with amplifier huts, shared-risk points at a river bridge and a tunnel, a second line system on the busiest route, and an express trunk with a regenerator.
- **Layered services**: fiber cables and strand assignments, line systems, wavelengths, customer circuits cross-connected at metro gateways, and an IP core riding on top, with editable link costs, equal-cost multipath, bundles and customer VPNs.
- **Equipment you can open**: every site has a chassis view with shelves, cards and pluggables, plus the power plant in a hut, the meet-me room at a gateway, and the building entrance at a customer site.

The geography, site names, CLLI codes and equipment are invented. Nothing here copies a real vendor's product or a real carrier's network.

## Modes

| Mode | What you do |
| --- | --- |
| **Sandbox** | Break anything and watch what the network does: cut a cable, fail a card, pull a jumper, kill site power. |
| **Drills** | 29 prepared faults with the cause hidden. Read the alarms, find the root cause, declare it, file the incident report. |
| **Live shift** | Faults arrive on their own, several at once. Work the queue against the SLA clock. |
| **Design** | Order a circuit from A to Z, single, diverse or protected, and see how it would be built before provisioning it. |

A 60-second demo, a guided tutorial, a twelve-chapter manual with worked examples, a glossary and an instructor answer key are in the **Menu**.

## Linking to a view

The **Share** button copies a link that opens the simulator on exactly what you are looking at. You can also write them by hand:

| Link ending | Opens |
| --- | --- |
| `#d=8` | Drill 8 |
| `#s=AUR-HUB` | A site (add `&v=1` for its chassis) |
| `#c=<circuit id>` | A circuit |
| `#r=VLY-CR1` | A router and the IP topology |
| `#m=2` | Design mode (`1` drills, `3` live shift) |

## What you can learn from it

- How a circuit is stitched together from an access wave, gateway cross-connects and long-haul trunks
- Reading fiber assignments, tracing a line system strand by strand, and running an OTDR
- OSNR, margin, modulation reach, Raman, tilt, dispersion and flex grid
- 1+1 protection, optical restoration, OTN rerouting, and what none of them cover
- Why "diverse" routes fail together, and why a protected site can still be single-threaded at the door
- How routers pick paths from link costs, and how one wrong cost or one missing route breaks service while every light is green
- How a failure that takes nothing down can still congest the IP layer
- NOC workflow: scoping, correlating alarms, tickets, escalation, handover

## Requirements

A browser with **WebGPU**. It is built for a desktop or laptop; on a phone or a narrow window it switches to a full-screen map with slide-up panels. Current Chrome and Edge work. Safari and Firefox depend on version. Without WebGPU the page explains what is missing and shows a still picture of the network in place of the live map.

Target hardware is a mid-range discrete GPU at 1440p, where it holds 60 fps.

## Controls

| Input | Action |
| --- | --- |
| Drag | Pan the map or chassis |
| Wheel / pinch | Zoom |
| Click | Select a site, fiber, card or jumper |
| Double-click a site | Open its chassis |
| Esc | Back to the map, or close the menu |
| Space | Pause / resume |
| F | Show frame rate and worst frame time |

The bottom panel also has a console that takes TL1-style commands. Type `HELP` there for the list.

## Running it locally

Download `index.html` and open it in a WebGPU-capable browser. If the map does not appear when opened straight from disk, serve the folder instead:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000/`.

## Saved data

Options, drill progress and saved sessions are kept in your own browser's local storage. Nothing is sent anywhere, and nothing is shared between visitors.

## How it is built

- Rendered with WebGPU directly; no Three.js, Babylon.js or other engine
- Fully procedural: terrain, icons and text are generated at startup, with no image, font or model files
- No per-frame JavaScript allocations; all GPU buffers are preallocated
- One file, about 275 KB minified (about 107 KB gzipped)

## Limitations

This is a teaching model, not a planning tool. Optical physics is simplified, timings are compressed (a splice that takes hours takes seconds here), the map is not strictly to scale, and submerged repeaters are shown as racks like any other amplifier site.
