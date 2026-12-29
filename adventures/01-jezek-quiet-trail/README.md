# Jezek and the Quiet Trail

<img src="assets/jezek-quiet-trail.jpg" alt="Jezek and woodland friends explore event-driven sensing on the Quiet Trail" width="500">

Artwork from the [Volatco Forest Creature Adventures](https://volatco.github.io/).

Jezek travels along a quiet trail. When the path is clear, Jezek continues; when an obstacle appears, Jezek turns. This first adventure uses a simple Alpha-style reflex to explore event-driven input and response on a GA144.

**Status:** scenario specified; implementation, SOFTSIM run and hardware run not yet completed.

## Goal

Process a finite sequence of path observations and produce one response for each observation. Start with one node; once its behavior is verified, explore a second node as an event producer or observer. The node assignments and communication method are deliberately not fixed until tested in the chosen arrayForth environment.

Read the [scenario](scenario.md), then follow the [SOFTSIM work area](softsim/README.md) and, when ready, the [Volatco work area](volatco/README.md).

## Completion criteria

- A versioned program and reproducible loading instructions exist.
- The scenario's expected response sequence is observed in SOFTSIM and recorded with the tool version.
- The same functional cases are observed on Volatco and recorded with board and wiring details.
- Any power or latency claims are backed by separately documented hardware measurements and thresholds.

The published [Quiet Trail adventure](https://volatco.github.io/) also calls for low-duty-cycle sensing and watchdog-safe operation. This initial reflex is a first step; event-driven idle behavior, power and watchdog safety remain future work until implemented and verified.
