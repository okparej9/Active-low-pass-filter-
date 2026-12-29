# Active low-pass filter

This ECE 314 Lab 4 design uses an inverting op-amp with a 1.2 kΩ input resistor and a 4.7 kΩ feedback resistor in parallel with 33 nF. The resistor ratio sets the low-frequency gain magnitude to 3.92. The feedback resistance and capacitance give a calculated cutoff of 1.026 kHz.

![Measured gain versus frequency with the cutoff marked](images/measured-bode-plot.png)

## Run the AC sweep

Open [active-low-pass-filter.asc](spice/active-low-pass-filter.asc) in LTspice. Run the AC analysis and probe `Vout`. The source has an AC magnitude of 1, and the sweep runs from 10 Hz to 100 kHz with 100 points per decade. Find the cutoff where the gain falls 3 dB below the passband level.

| Measurement | Calculated | Bench result |
| --- | ---: | ---: |
| Low-frequency gain magnitude | 3.92 | 3.55 |
| Cutoff frequency | 1.026 kHz | Approximately 1.14 kHz |

The [frequency-sweep workbook](data/frequency-sweep.xlsx) contains the measured input and output voltages. The [lab report](docs/ECE314_Lab4_Active_Low_Pass_Filter_Report_With_Lab_Images.pdf) documents the breadboard, measurements, and cutoff calculation.
