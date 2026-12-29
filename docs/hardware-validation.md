# Hardware validation

Hardware work follows a functional scenario, but is a separate experiment. Check the [Volatco board documentation](https://volatco.github.io/) and the documentation for the specific board revision before wiring or changing jumpers.

For each run, record the board revision and configuration, supply and voltage, tool and program versions, pin map, wiring, reset procedure, test inputs, observations, and pass/fail outcome. Choose measurable thresholds before collecting timing or power results, and record instruments and measurement conditions.

1. Review the pin map, voltage levels and board operating mode for the actual setup.
2. Start with the smallest reproducible program and the functional cases specified by the adventure.
3. Record the observed outputs alongside the expected outputs. Preserve failures and unexpected behavior.
4. If the experiment calls for it, measure timing, current or recovery on the board using an appropriate instrument and documented method.

Do not infer physical timing, power or watchdog behavior from SOFTSIM. Board-specific I/O, reset, watchdog and external devices need their own verified models before simulation can support claims about them.
