# Quiet Trail scenario

## Contract

Each input is one observation. `clear` produces `continue`; `obstacle` produces `turn`. Process observations in order and emit exactly one corresponding response per observation. There is no memory across observations in this initial reflex. How observations are encoded and delivered is an implementation choice to be recorded with the program.

| Observation number | Input | Expected response |
| --- | --- | --- |
| 1 | clear | continue |
| 2 | clear | continue |
| 3 | obstacle | turn |
| 4 | obstacle | turn |
| 5 | clear | continue |

A functional pass requires the five responses in this order, with no missing or extra responses for the five supplied observations. The repeated obstacle checks that the rule applies to each observation, not just transitions. Invalid inputs and behavior after the sequence are not specified by this first scenario.

## Mapping to the machine

- Initial node assignment: **to be selected and recorded**.
- Input/output encoding, initial state and observation method: **to be specified with the implementation**.
- Optional second-node communication: **future experiment**.
- Physical pin mapping: **to be specified for the actual board setup**.

This is a functional contract. It does not specify latency, power, watchdog behavior, or a sensor circuit.
