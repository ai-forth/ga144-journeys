# GA144 Journeys

Forest creature adventures for exploring what can be done with Volatco, using SOFTSIM and, where available, real hardware. Each adventure connects a small creature behavior to an experiment that can be reproduced and checked.

Start with [Jezek and the Quiet Trail](adventures/01-jezek-quiet-trail/README.md). It specifies an Alpha-style reflex and a first path from a functional simulation to a board experiment. The scenario and workflows are starting specifications; no implementation or test results are claimed yet.

## Adventures

The first six adventures are collected from [Volatco Forest Creature Adventures](https://volatco.dev/adventures/); the seventh is inspired by Cartheur's Raven journey, and the eighth explores the chip's own landscape. Each is a starting point for an experiment.

- [Jezek and the Quiet Trail](adventures/01-jezek-quiet-trail/README.md) — event-driven sensing and low idle draw.
- [Viver and the Signal Bridge](adventures/02-viver-signal-bridge/README.md) — inter-node sensor data transfer.
- [Owl at J8](adventures/03-owl-at-j8/README.md) — serial debugging and reset.
- [Fox in the Rain](adventures/04-fox-in-the-rain/README.md) — noisy and intermittent inputs.
- [Hedgehog Night Watch](adventures/05-hedgehog-night-watch/README.md) — watchdog recovery.
- [Badger Power Audit](adventures/06-badger-power-audit/README.md) — idle, active and burst power measurements.
- [Veyva and the Hidden Signal](adventures/07-veyva-hidden-signal/README.md) — trace a word between nodes and follow the evidence.
- [Neighbors on the Die](adventures/08-neighbors-on-the-die/README.md) — explore a word passing between adjacent nodes inside one chip.

## Guides

- [Getting started with SOFTSIM](docs/setup-softsim.md)
- [Adventure template](docs/adventure-template.md)
- [Hardware validation](docs/hardware-validation.md)

## Sources and scope

The [Volatco documentation](https://volatco.github.io/) introduces the forest creature adventures and describes the board. The related [EAMI project](https://github.com/cartheur/aiventure-eami) provides a progression of creature behaviors. The [arrayForth 3 manual](https://greenarrays.com/home/documents/greg/DB013-221112-aFUSER.pdf) documents SOFTSIM and its loading facilities.

SOFTSIM is a functional model: its manual does not promise hardware-equivalent timing. Treat power, physical timing, electrical behavior, and board recovery as hardware measurements. Record the exact tool and board versions used for every experiment.


