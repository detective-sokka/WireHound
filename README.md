# WireHound

<img src="./WireHound.jpeg" alt="WireHound dog logo" width="240">

WireHound is a small packet analyzer for learning C++ networking and multithreading. Its goal is to make live TCP and UDP traffic easy to inspect and show how each packet relates to the seven layers of the OSI model.

## Technology

- **Language** — C++26
- **Networking library** — To be selected
- **Concurrency** — C++ multithreading to keep the interface responsive during capture

## Interface design

Choose a network interface and start or stop live capture. The packet list shows the timestamp, protocol, source and destination addresses and ports, and captured length. Select a packet to open a detail pane organized by OSI layer.

The detail pane lists all seven layers for every packet. Show decoded fields where available and mark layers as unavailable when the capture or protocol does not expose enough information.

| Layer | What the pane can show |
| --- | --- |
| 1 · Physical | Capture interface context, when available. Raw signals are outside ordinary packet captures. |
| 2 · Data Link | Ethernet frame type and source and destination MAC addresses |
| 3 · Network | IPv4 or IPv6 addresses and header fields |
| 4 · Transport | TCP or UDP ports and header fields |
| 5 · Session | Session information when identifiable in a supported protocol |
| 6 · Presentation | Encoding or encryption information when identifiable |
| 7 · Application | Application protocol and decoded fields when supported |

**Status** · Project setup.
