# Getting started with SOFTSIM

SOFTSIM is the software simulator supplied with arrayForth 3 for exploring the behavior of GreenArrays computers. It represents two GA144 chips and lets you inspect individual nodes, step execution, and investigate communication. For this project, use it to develop the functional behavior of a forest creature before trying that behavior on Volatco.

This guide follows the [arrayForth 3 User's Manual, section 7](https://greenarrays.com/home/documents/greg/DB013-221112-aFUSER.pdf#page=48), especially its simulator display and controls. Commands and examples below refer to that manual's version; check the documentation supplied with your installation if its behavior differs. This repository does not include arrayForth or SOFTSIM, and the project has not yet verified a complete Jezek program or loading workflow.

## What you need

- An arrayForth 3 distribution containing SOFTSIM, obtained and installed according to the provider's instructions and license.
- A supported host and display large enough for the simulator window. The manual notes that selecting a smaller font may help if the window cannot enlarge.
- The [arrayForth manual](https://greenarrays.com/home/documents/greg/DB013-221112-aFUSER.pdf), and ideally a basic familiarity with Forth, F18 nodes, stacks and registers.
- A working copy of this repository for keeping your scenario and notes. Keep a backup of your arrayForth working files before editing blocks.

Record the arrayForth release, host operating system and any configuration you use. Different distributions or board-specific installations may have different examples and block layouts; do not assume a block number is unused.

## First session: open and explore

1. Start arrayForth 3 on the host. A physical Volatco is not needed for this first exploration.
2. At the arrayForth command line, enter:

   ```forth
   SOFTSIM LOAD
   ```

3. Look for the full chip view, with two 8-by-18 arrays and chip 1 above chip 0. The left-hand overview shows a 4-by-8 region; the focus view gives details for one node. The lower-right terminal accepts Forth commands.
4. Select a node in the terminal, for example:

   ```forth
   8 SEE
   ```

   The manual uses the `cyyxx` node-number convention. Note the focus node's number, registers, next instruction, and whether it is active or suspended. `OTHER` returns to the previous focus node.
5. Enter `OVIEW` and use the I, J, K and L keys to reposition the overview, following the instructions displayed by your installation. Compare its highlighted region with the full chip view.
6. Try `SS` to single-step; the manual says each keystroke advances a step and Enter exits single-step mode. Observe the focus node as you step. Without a loaded experiment, do not expect to see the Jezek scenario running.

In the manual's display, blue indicates a suspended node, yellow an active node, and red a presumed dead node after an undefined operation. Suspension can be normal: a node may be waiting for a port operation or a pin event. The focus display shows the state before the next simulated operation, or an operation still suspended or delayed. See section 7 of the manual for the complete display and control descriptions.

## Loading an experiment

Opening SOFTSIM does not automatically load this repository's adventures. A reproducible experiment needs node code, an initial state, a loading description, inputs, and a way to observe outputs. The manual describes **boot descriptor language (BDL)** for defining node initialization in SOFTSIM and for constructing boot streams; consult its BDL and SOFTSIM chapters and examples in your distribution.

For your first program, start from an example supplied with the installed version and follow its instructions exactly. Identify the node it loads, select that node with `SEE`, and single-step to compare its register or stack values with what the example predicts. Record the source block numbers and commands you actually used. Do not copy a hardware boot or flash-writing procedure into a simulator session without understanding which system it targets.

Once an example works, implement the [Jezek scenario](../adventures/01-jezek-quiet-trail/scenario.md) in a single node. Define how `clear`, `obstacle`, `continue` and `turn` are encoded and how each observation is supplied and collected. Record the exact source, block allocation, initial state and loading steps in the [SOFTSIM work area](../adventures/01-jezek-quiet-trail/softsim/README.md). The repository does not yet provide those steps or a verified I/O testbed.

## Useful controls

| Command | Purpose in the arrayForth 3 manual |
| --- | --- |
| `nn SEE` | Select node `nn` as the focus node. |
| `OTHER` | Switch to the previous focus node. |
| `OVIEW` | Reposition the overview with I, J, K and L. |
| `SS` | Single-step with keystrokes; press Enter to exit. |
| `n SUPER` | Run `n` steps without updating the display on every step. |
| `a s nn BREAK` | Set a breakpoint at address `a`, slot `s`, on node `nn`. |
| `nn -BREAK` | Clear the breakpoint for node `nn`. |

Use the manual and on-screen help for command details, numeric conventions, and version-specific behavior. Start with single steps and a small program before running larger batches.

## Keep a useful experiment record

For each run, save the date, host and arrayForth version, repository revision, source and block numbers, node map, initial state, exact loading and execution steps, input sequence, expected output and observed output. Mark the result **pass**, **fail**, or **not run**. If behavior differs from the expectation, keep the observation and enough state to reproduce it; do not silently change the expected result.

For Jezek, the initial functional pass is the five responses in the scenario, in order, without missing or extra responses. Add a second node only after the single-node behavior can be reproduced.

## What simulation can and cannot tell you

SOFTSIM aims to reproduce functional values, not the actual timing of asynchronous hardware. Its displayed cycles and approximate time are simulation abstractions. A simulated pass is useful evidence about the tested logic, but does not establish hardware latency, power consumption, electrical behavior, watchdog recovery, or correctness for all asynchronous interleavings. External devices and inputs also need appropriate testbeds; do not assume a peripheral or Volatco board circuit is modeled.

When moving to hardware, repeat the functional cases and make separate measurements using the [hardware validation guide](hardware-validation.md).

## If you get stuck

- **The simulator window does not fit:** try a smaller font as suggested in the manual, and check the host's display settings.
- **A command is unknown:** check that SOFTSIM loaded successfully and compare your release's manual and on-screen help with this guide.
- **A node is suspended:** inspect its current operation and ports; waiting can be intended. Check that the sending node or testbed has actually been loaded and started.
- **A node turns red or behavior is unexpected:** record its node number, instruction, registers and load steps, then compare them with the example and initial state. Reset or reload according to your version's instructions.
- **You cannot supply the scenario input:** first establish a documented input mechanism or testbed for the installed version. A story-level input is not automatically a simulated pin or port.
