# Veyva and the Hidden Signal

<img src="assets/veyva-hidden-signal.png" alt="Veyva the Raven follows a word between nodes and carries a golden question token" width="500">

Veyva follows a signal through a quiet forest of computers. A message enters the trail, but where does it go, and what happens if its next neighbor is not ready?

**Status:** proposed adventure; implementation and validation not yet completed. The title and activity below are a project proposal inspired by the [Veyva the Raven journey](https://cartheur.com/pages/journeys/raven/), which describes an observe–connect–continue path. The poster is newly generated using the [original Veyva character image](assets/veyva-raven.png) from that page as a reference.

## Objective

Trace one word through a two-node producer and receiver, relate the observed node states to the program's communication operations, and use the evidence to formulate the next experiment.

## Activity: follow one word

1. **Observe:** Choose a recognizable test word and document the expected route from a producer to an adjacent receiver. Run the nodes in SOFTSIM and inspect the producer, receiver, and their communication states. Record the word and observations.
2. **Connect:** Compare the observed states with the send and receive operations in the source. Repeat with the receiver initially not ready; record what each node is doing before allowing the exchange to continue. Define the setup precisely when the implementation is written.
3. **Continue:** Compare the received word with the sent word. Record an unanswered question as Veyva's “golden token” for the next experiment—for example, what changes when more than one word is sent.

A proposed functional pass requires the receiver to obtain the chosen word unchanged in both the ready and initially-not-ready cases, with the steps and observations reproducible. Specify any additional assumptions, reset steps and how readiness is controlled before running the test. The word encoding, node assignments and source code remain to be designed.

## Hardware and simulation

Start with the [SOFTSIM guide](../../docs/setup-softsim.md), and record the tool version, node map, source, input, and observed states. SOFTSIM can help explore functional communication; it cannot establish physical timing. If a hardware version is developed, repeat the functional cases and record the setup using the [hardware validation guide](../../docs/hardware-validation.md).

This journey complements [Viver and the Signal Bridge](../02-viver-signal-bridge/README.md): Veyva focuses on tracing and explaining a single exchange, while Viver explores repeatable sensor-data transfer and measured timing.
