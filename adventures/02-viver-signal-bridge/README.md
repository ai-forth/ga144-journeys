# Viver and the Signal Bridge

<img src="assets/viver-signal-bridge.jpg" alt="Viver and the Signal Bridge adventure artwork" width="500">

Artwork adapted from the [Volatco Forest Creature Adventures](https://volatco.dev/adventures/). Adventure premise from Volatco.

**Status:** collected from the published adventure list; implementation and validation not yet completed.

## Objective

Forward sensor data between two nodes with bounded latency.

**Hardware focus:** Inter-node messaging and pin routing.

**Expected outcome:** Repeatable packet transfer with measured timing.

## Timing context

A single word of data transferred over a port between neighboring nodes takes approximately **5.0 ns**, as supplied for this adventure. This is a per-word node-to-node interval, not a measured end-to-end packet latency or a result from this experiment. Actual behavior and complete packet timing should be measured on the hardware under the conditions used.

## Developing the adventure

Define the data representation, node assignments, communication path, test packets, and acceptance criteria. Verify functional transfer in SOFTSIM; measure latency on hardware.

Document the signal path and pin map, measurable pass/fail criteria, a minimal reproducible program, and test notes as appropriate. Record simulation and hardware results separately. See the [adventure template](../../docs/adventure-template.md), [SOFTSIM guide](../../docs/setup-softsim.md), and [hardware validation guide](../../docs/hardware-validation.md).
