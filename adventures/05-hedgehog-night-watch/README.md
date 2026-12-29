# Hedgehog Night Watch

<img src="assets/hedgehog-night-watch.jpg" alt="Hedgehog Night Watch adventure artwork" width="500">

Artwork and adventure premise from [Volatco Forest Creature Adventures](https://volatco.dev/adventures/).

**Status:** collected from the published adventure list; implementation and validation not yet completed.

## Objective

Run long-duration watchdog validation with periodic health beacons.

**Hardware focus:** J5 mode selection and watchdog pulse source on J7.

**Expected outcome:** Automatic recovery from forced hangs.

## Developing the adventure

Define the health beacon, forced-hang procedure, recovery observation and duration. Verify the actual board configuration and watchdog behavior on hardware.

Document the signal path and pin map, measurable pass/fail criteria, a minimal reproducible program, and test notes as appropriate. Record simulation and hardware results separately. See the [adventure template](../../docs/adventure-template.md), [SOFTSIM guide](../../docs/setup-softsim.md), and [hardware validation guide](../../docs/hardware-validation.md).
