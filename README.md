# 0-3-5-7-6 Sequence Counter

A 3-bit synchronous counter built in Logisim with J-K flip-flops. It steps through the sequence 0, 3, 5, 7, 6 and repeats. The current state is shown on three LEDs and a 7-segment display.

## Sequence

| Present State (ABC) | Next State (ABC) |
|---------------------|------------------|
| 000 (0)             | 011 (3)          |
| 011 (3)             | 101 (5)          |
| 101 (5)             | 111 (7)          |
| 111 (7)             | 110 (6)          |
| 110 (6)             | 000 (0)          |

States 001, 010, and 100 are not part of the sequence and are treated as don't cares.

## Design

- State table with J-K flip-flop inputs for A, B, and C
- K-maps used to simplify the flip-flop input equations
- Circuit built from three J-K flip-flops, AND/OR gates, and a shared clock
- Outputs: LEDs for A, B, C and a 7-segment display

## Files

- `0-3-5-7-6_Sequence_Logism.circ` - Logisim circuit
- `StateTable_K-Maps_CircuitDiagram.pdf` - handwritten state table, K-maps, and circuit diagram
- `0.png`, `3.png`, `5.png`, `6.png`, `7.png` - screenshots of the circuit at each state

## How to Run

1. Open `0-3-5-7-6_Sequence_Logism.circ` in Logisim.
2. Go to Simulate and turn on Ticks Enabled, or click the clock with the Poke tool to step manually.
3. Watch the LEDs and 7-segment display change with each clock pulse.

## Tools

- Logisim 2.7.1
