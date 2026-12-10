# 8T CMOS SRAM in Cadence Virtuoso

P. Charan · Fundamentals of VLSI AAT, B.M.S. College of Engineering

I designed a one-bit 8-transistor SRAM cell in Cadence Virtuoso using the gpdk090 CMOS process. I integrated a PMOS read-bitline precharge device and a differential sense amplifier, then verified write, hold and read operation in Spectre with a 1 V supply and a 10 fF read-bitline load.

## Bitcell and read path

![Transistor-level 8T SRAM schematic in Cadence Virtuoso](images/bitcell-schematic.png)

Four transistors form two cross-coupled inverters that hold complementary values at Q and QB. Two NMOS devices connect WBL and WBLB to the storage nodes during write. A separate two-NMOS stack discharges the precharged read bitline (RBL) when RWL is high and QB is high. Because QB drives a gate in that stack, the read-bitline discharge current bypasses the storage nodes. The differential sense amplifier compares RBL against a 0.5 V reference and buffers the result at DATA_OUT.

## Transient verification

| Spectre waveform | Settled DATA_OUT in the three read windows |
| --- | --- |
| [Original write sequence](images/transient-010.png) | 0 → 1 → 0 |
| [Reversed write sequence, annotated](images/transient-101-annotated.png) | 1 → 0 → 1 |

![Cadence ViVA waveform for the original zero, one, zero sequence](images/transient-010.png)

Each run spans 60 ns. The approximate read windows are 16–19, 36–39 and 56–59 ns. The plotted data show Q and QB remaining complementary through the tested reads. The ADE calculator captures include preliminary timing and supply-current readings. See the results notes for the event and measurement details.

## Project files

| File | Contents |
| --- | --- |
| [Design and simulation guide](docs/README.md) | Circuit blocks, supply and stimulus settings, and Cadence workflow |
| [Simulation results](docs/results.md) | Timing windows, expected read levels, and preliminary ADE readings |
| [Figure index](images/README.md) | Original schematic, testbench, ViVA waveforms, and ADE captures |
| [AAT report](docs/aat-report.pdf) | Circuit design, simulation evidence, discussion and references |
| [Presentation PDF](docs/aat-presentation.pdf) · [Editable PowerPoint](docs/aat-presentation.pptx) | 30 slides covering the design, three operating cycles and results |

The repository contains schematic-level documentation and screenshots. Re-running the original simulation requires the Cadence library and gpdk090 model setup. A matched 6T comparison, static noise margin characterization, and layout verification remain outside the demonstrated scope.
