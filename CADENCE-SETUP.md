# Design and simulation in Cadence

This guide documents the original schematic workflow. Use Cadence Virtuoso with gpdk090 devices, ADE L for setup, Spectre for transient simulation, and ViVA for plotting. The native Cadence cellviews, Spectre netlist, PDK models and raw simulation database were unavailable for this repository. The [schematic captures](images/README.md) and the [presentation](8T-SRAM-PRESENTATION.pdf) document the wiring and settings.

## Schematic hierarchy

| Cell | Function |
| --- | --- |
| `SRAM_8T` | Cross-coupled CMOS inverters, two WWL-controlled write access devices, and the RWL/QB-controlled read stack |
| `Precharge` | PMOS with source and bulk at VDD, gate at PREB, and drain at RBL |
| `Sense_Amplifier` | RBL/VREF differential pair, current-mirror load, VBIAS-controlled tail device, and two CMOS output inverters |
| `SRAM_8T_TB` | Integrates the cell and peripherals with the voltage sources and a 10 fF RBL-to-ground capacitor |

The screenshots in the [figure index](images/README.md) show the bitcell, symbols, individual peripherals, and complete testbench. The original Cadence captures identify the project library as `FOV_AAT_8T_SRAM`.

## Supply and stimulus

| Signal | Testbench setting |
| --- | --- |
| VDD | 1.0 V DC |
| VREF | 0.5 V DC |
| VBIAS | 0.6 V DC |
| RBL load C0 | 10 fF |
| WBL / WBLB | Complementary 0 V / 1 V write data. For 0 → 1 → 0, WBL is high near 20–40 ns. Swap the two voltage levels on both sources for 1 → 0 → 1. |
| WWL | Active high, 20 ns period, high near 1–5 ns of each cycle |
| PREB | Active low, 20 ns period, low near 10–14 ns of each cycle |
| RWL | Active high, 20 ns period, high near 16–19 ns of each cycle |

The timing windows are approximate readings from the waveform. The schematic labels indicate 100 ps rise time on the pulse sources.

## ADE L procedure

1. Build the three schematic blocks, create their symbols, and connect them in the testbench. Tie them to the same supply and ground and connect the 10 fF load from RBL to ground.
2. Check and save the testbench. Configure ADE L with Spectre and the locally installed gpdk090 model setup.
3. Set transient stop time to 60 ns. Save `WBL`, `WBLB`, `WWL`, `RWL`, `PREB`, `Q`, `QB`, `RBL` and `DATA_OUT` as outputs.
4. Netlist and run. In ViVA, check the write with WWL high, the hold interval with both word lines low, and the read with RWL high after PREB returns high. Sample DATA_OUT after settling in the RWL window.
5. To exercise the complementary sequence, swap the pulse voltage levels for both write bitlines and rerun with the same control timings. Compare with the [annotated 1 → 0 → 1 capture](images/transient-101-annotated.png).

See [simulation results](SIMULATION-RESULTS.md) for the observed states, measurement method and ADE readouts.

## Early Spectre netlist excerpt

The [original debug excerpt](SPECTRE-DEBUG-EXCERPT.txt) records the precharge circuit, an earlier seven-transistor sense-amplifier revision, source settings and an early 40 ns transient command. It begins after the bitcell definition and captures the malformed WBL parameters from that debugging step. Consult the final schematics and 60 ns waveforms above for the completed revision.
