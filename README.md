# 8T CMOS SRAM in Cadence Virtuoso

P. Charan · Fundamentals of VLSI, B.M.S. College of Engineering

I designed a one-bit, 8-transistor SRAM cell in Cadence Virtuoso using the gpdk090 CMOS process. I integrated a PMOS read-bitline precharge device and a differential sense amplifier, then used Spectre to verify write, hold and read operation at 1 V with a 10 fF read-bitline load.

[Presentation PDF](8T-SRAM-PRESENTATION.pdf) · [Editable PowerPoint](8T-SRAM-PRESENTATION.pptx) · [Cadence setup](CADENCE-SETUP.md) · [Simulation results](SIMULATION-RESULTS.md) · [All figures](images/README.md)

## Bitcell and read path

![Transistor-level 8T SRAM schematic in Cadence Virtuoso](images/bitcell-schematic.png)

Four transistors form two cross-coupled inverters that hold complementary values at Q and QB. Two NMOS devices connect WBL and WBLB to the storage nodes during write. A separate two-NMOS stack discharges the precharged read bitline (RBL) when RWL and QB are high. QB drives a gate in that stack, so the read-bitline discharge current bypasses the storage nodes. The differential sense amplifier compares RBL with a 0.5 V reference and buffers the result at DATA_OUT.

[Integrated testbench](images/integrated-testbench.png) · [PMOS precharge](images/pmos-precharge.png) · [Differential sense amplifier](images/sense-amplifier.png)

## Transient verification

Both runs span 60 ns. The three read windows are approximately 16–19, 36–39, and 56–59 ns. Q and QB remain complementary during the tested reads.

| Waveform | Settled DATA_OUT |
| --- | --- |
| Original write sequence | 0 → 1 → 0 |
| Complementary write sequence | 1 → 0 → 1 |

**Original sequence**

![Cadence ViVA waveform for the 0, 1, 0 sequence](images/transient-010.png)

**Complementary sequence with write, precharge and read windows marked**

![Annotated Cadence ViVA waveform for the 1, 0, 1 sequence](images/transient-101-annotated.png)

The [simulation results](SIMULATION-RESULTS.md) include the timing windows and preliminary ADE calculator readings. The [Spectre debug excerpt](SPECTRE-DEBUG-EXCERPT.txt) records an earlier testbench revision.

## Reproducing the simulation

The [Cadence setup guide](CADENCE-SETUP.md) documents the schematic hierarchy, supplies, stimulus, and outputs. An exact rerun requires the original Virtuoso library, final Spectre netlist and licensed gpdk090 model setup. The raw simulation database would support further measurements from the original run. Read and hold static noise margin, a matched 6T comparison, and layout verification are outside the demonstrated scope.
