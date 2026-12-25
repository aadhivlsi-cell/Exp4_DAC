# 4-bit binary-weighted DAC in eSim

**23EVC31 · Mixed Signal IC Laboratory · Experiment 4** · [All 7 eSim projects and results](https://github.com/aadhivlsi-cell/Exp3_ADC/blob/main/eSim-Mixed-Signal-IC-Lab.md)

An LM741 sums four weighted inputs. Each increment in the digital code lowers the ideal output by 0.625 V.

[Download project ZIP](https://github.com/aadhivlsi-cell/Exp4_DAC/archive/refs/heads/main.zip) · [Circuit, waveforms and results](Exp4_Results.pdf) · [Simulation data](Waveforms.csv)

## Run the simulation

1. Extract the ZIP. Rename the folder containing `Exp4_DAC.proj` to `Exp4_DAC` so the folder and project names match.
2. In FOSSEE eSim, choose **Open Project** and select that folder.
3. Select the project in the sidebar and click **Simulation**. The Ngspice netlist is ready, so skip KiNg for the first run.
4. Select `vout`, `vd`, `vc`, `vb`, `va` and click **Plot**.

Read D C B A from most to least significant. For 1111, compare the simulated −9.370 V with the ideal −9.375 V.

[Editable KiCad schematic](Exp4_DAC.kicad_sch) · [Ngspice netlist](Exp4_DAC.cir.out) · [Setup and model notes](README.txt)

## More eSim experiments

- 3 · [2-bit flash ADC](https://github.com/aadhivlsi-cell/Exp3_ADC)
- 5 · [LM741 voltage follower](https://github.com/aadhivlsi-cell/Exp5_LM741)
- 6 · [Non-inverting Schmitt trigger](https://github.com/aadhivlsi-cell/Exp6_Schmitt)
- 7 · [Sample and hold circuit](https://github.com/aadhivlsi-cell/Exp7_SampleHold)
- 8 · [Waveform sampling and reconstruction](https://github.com/aadhivlsi-cell/Exp8_Sampling)
- 9 · [PWM LED dimmer](https://github.com/aadhivlsi-cell/Exp9_PWM)
