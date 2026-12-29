# GA144 Journeys

Forest creature adventures for exploring what can be done with Volatco, using SOFTSIM and, where available, real hardware. Each adventure connects a small creature behavior to an experiment that can be reproduced and checked.

Start with [Jezek and the Quiet Trail](adventures/01-jezek-quiet-trail/README.md). It specifies an Alpha-style reflex and a first path from a functional simulation to a board experiment. The scenario and workflows are starting specifications; no implementation or test results are claimed yet.

## Guides

- [Getting started with SOFTSIM](docs/setup-softsim.md)
- [Adventure template](docs/adventure-template.md)
- [Hardware validation](docs/hardware-validation.md)

## Sources and scope

The [Volatco documentation](https://volatco.github.io/) introduces the forest creature adventures and describes the board. The related [EAMI project](https://github.com/cartheur/aiventure-eami) provides a progression of creature behaviors. The [arrayForth 3 manual](https://greenarrays.com/home/documents/greg/DB013-221112-aFUSER.pdf) documents SOFTSIM and its loading facilities.

SOFTSIM is a functional model: its manual does not promise hardware-equivalent timing. Treat power, physical timing, electrical behavior, and board recovery as hardware measurements. Record the exact tool and board versions used for every experiment.


