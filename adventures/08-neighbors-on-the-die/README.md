# Neighbors on the Die

<img src="assets/neighbors-on-the-die.jpg" alt="Two woodland creatures pass a glowing seed between neighboring rooms in a chip landscape" width="500">

Pip the hedgehog wakes in a tiny room in a landscape of repeating paths. Next door, Fern the rabbit is sorting seeds. Pip has found a bright golden seed and wants to share it. There is a doorway between their rooms, but when Pip arrives, Fern is busy and cannot take it just yet.

Pip waits at the doorway. When Fern is ready, the seed passes safely from one neighbor to the other. Together they wonder: would the same seed make it through if Fern asked another neighbor to carry it onward?

Pip and Fern's rooms represent neighboring processing nodes **inside one GA144 chip**. The seed represents a data word, and the doorway represents their shared on-chip communication path. Their story gives us a way to explore an exchange and the wait for a neighbor.

The illustration is AI-generated, using the supplied die photograph and the Quiet Trail artwork as visual references.

**Status:** exploratory adventure; the program and experiments have not yet been implemented or tested.

## Look at the landscape

![Light illustrative rendering of the GA144 die](assets/ga144-die-light.jpg)

This AI-generated lighter rendering is based on the [supplied die photograph](../../images/G144A12-die-map.png). The repeated structures give a sense of the landscape inside one chip. The rendering is illustrative and may alter details: it does not identify individual node numbers, ports, or a verified signal route. Use a documented GA144 node map to make those assignments.

## The challenge

Send one recognizable word from a node to an adjacent node on the same chip, then see what happens when the receiver is not yet ready. The connection is an on-chip neighbor port; no board-to-board link is involved. External pins or board wiring would only be relevant if the experiment later adds input or output beyond the chip.

1. Choose two adjacent nodes from a documented node map. Record their node numbers, the sender's port, and the receiver's corresponding port. Sketch their position on a logical map; do not infer coordinates from this photograph alone.
2. Write a small sender and receiver in arrayForth. Record the test word, initial state, loading steps, and how the received word will be inspected.
3. In SOFTSIM, run the exchange and check that the receiver gets the same word. Record the source, tool version, and observations.
4. Repeat with the receiver initially unable to receive. Observe the sender before making the receiver ready, then check whether the word arrives unchanged. Record exactly how readiness was controlled.

Use the same recognizable word, for example decimal `42`, in each case:

| Case | Setup | What to look for |
| --- | --- | --- |
| Fern is ready | Start the receiver before the sender offers the word. | The receiver obtains `42`. |
| Fern is busy | Start the sender while the receiver is not yet performing its receive. Inspect the sender, then let the receiver receive. | Record the sender's state while waiting; the receiver eventually obtains `42`. |

For each case reset to a known starting state and record how the order was controlled. The proposed functional pass is an unchanged received word in both cases, with the setup and observations reproducible. The waiting state is an observation to check against the program and simulator, not a result claimed here. Node assignments and code are still to be designed.

### Pip's field notes

Record the simulator version, node numbers and ports, test word, source and loading steps, the action used to hold and release the receiver, and what each node did. Mark each case **not run**, **pass**, or **fail**, and keep the raw observations alongside the result. A picture of the die helps us imagine the setting; the logical node map and the experiment tell us which neighbors actually communicate.

## Continue the journey

What changes when the word passes through a third node? Draw each hop on the logical node map and test it before adding timing measurements. SOFTSIM is useful for functional exploration, but does not establish physical timing. For a hardware follow-up, document the board and setup and measure separately; see the [SOFTSIM guide](../../docs/setup-softsim.md) and [hardware validation guide](../../docs/hardware-validation.md).
