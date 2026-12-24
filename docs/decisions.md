# Design decisions

## 1. Why an FIR equalizer?

Long optical fibres **smear** the signal: each bit leaks into its neighbours.
Coherent modems (like Ciena's WaveLogic) undo this with digital filters.
I chose a small complex FIR equalizer because:

- it's a real building block of coherent DSP chips
- it involves real trade-offs: speed vs. size vs. power
- it's small enough to design, verify and lay out on my own