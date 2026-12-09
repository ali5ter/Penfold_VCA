> **⚠️ Archived 2026-12-09. No longer maintained.**

# Penfold_VCA

[KiCad](https://www.kicad.org/) project for the circuit and PCB of R.A. Penfolds VCA design which I adapted as a
Eurorack powered module. The original circuit is taken from
[the book, "Electronic Synthesiser Construction" by R. A. Penfold](https://sdiy.info/wiki/Penfold_synthesiser),
published by Babani in 1986.

I have kept to the original design as much as possible, but added power and switched INT.CV via
[a Eurorack spec bus](https://doepfer.de/home_e.htm).

## Status

The module was manufactured and was silent. The root cause was a labelling error, not a circuit design error:
two global labels named `3` merged the CV control path into the audio output net
([issue #1](https://github.com/ali5ter/Penfold_VCA/issues/1)). Component values are a faithful 1:1 copy of
Penfold's original circuit (BP185, Fig. 10).

The schematic and PCB fix is committed and verified in KiCad (netlist export and DRC). The physical board has
been patched with the single cut described below and continuity-checked; a bench test is still pending.

## The bug and the fix

Net `3` carried both the audio output (C3.2, J5.T, J6.3) and the CV control path (SW1.2, U2.3). As a result the
CV/envelope never reached the LM13600 bias input (U1.1 via R1), the CA3140 buffered the audio output instead of
the CV, and a gate/CV source patched to CV In clamped the audio output to a DC level — silence.

- **Schematic:** the two global labels on U2 (CA3140) pin 3 and SW1 pin 2 were renamed from `3` to `4`. Net `3`
  is now audio output only (C3.2, J5.T, J6.3); net `4` is the CV path (SW1.2, U2.3). Net `1` (R1.2 → U1.1) is
  unchanged.
- **PCB:** updated from the schematic, and the B.Cu track chain joining U2.3 to C3.2 was deleted. The F.Cu chain
  SW1.2 → U2.3 and the audio output tracks are unchanged. DRC passes with no errors and no unconnected items.
- **Manufacturing files:** the gerbers, drill, BOM and position files in `manufacturing/` were re-exported from
  the fixed design, so a re-spin no longer reproduces the short.

## Patching an existing board (no re-spin)

One cut, no jumper wires:

1. Cut the **bottom-side (B.Cu)** trace between U2 pin 3 and C3 pad 2 — easiest on the horizontal run at
   y ≈ 111 mm, between x ≈ 144 and 157 mm.
2. Leave the top-side connection between SW1 pad 2 and U2 pin 3 intact; that is the CV path.

Verify with a continuity tester before applying power:

- SW1 pad 2 ↔ U2 pin 3: continuity (CV path intact)
- U2 pin 3 ↔ C3 pad 2: open (the short is gone)

Bench test: VCO → Audio In, sequencer gate → CV In, amp or scope on Audio Out. The VCA should open and close
with the gate.
