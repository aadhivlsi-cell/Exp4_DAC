23EVC31   /   Experiment 4   /   4-bit binary-weighted DAC

1. Extract All into Exp4_DAC. Keep the model files together.
2. In eSim choose Open Project and select the folder containing Exp4_DAC.proj.
3. Select Exp4_DAC and click Simulation directly. Skip KiNg for this run.
4. Plot vout for the descending staircase. Plot vd, vc, vb and va separately
   to see the counter. Compare with Exp4_Results.pdf and Observations.csv.

The diagram on manual page 30 assigns D to the 1k MSB and A to the 8k LSB.
Page 32 reverses those letter headings. Read codes as D C B A throughout.
The ideal output in volts is -(VD + VC/2 + VB/4 + VA/8), using volts
for each input. The 1k feedback resistor is R5. With 5 V logic, 1000
gives -5 V ideally. The LM741 model has a small offset.

I chose the LM741 with +/-15 V supplies and 312.5 us per code to fit
all 16 codes into the specified 5 ms. The included CSVs are static
results from Ngspice 44.2. Observations use each step's midpoint.

If converting after edits, check KiNg > Transient before converting.
Start 0 sec, step 10 us, stop 5 ms. For xu1 select the lm_741 folder
if prompted. Pulse fields are saved in the project XML.
Initial, high, delay, rise, fall, width and period are listed below.

v1 va 0 pulse(0 5 312.5u 100n 100n 312.4u 625u)
v2 vb 0 pulse(0 5 625u 100n 100n 624.9u 1250u)
v3 vc 0 pulse(0 5 1250u 100n 100n 1249.9u 2500u)
v4 vd 0 pulse(0 5 2500u 100n 100n 2499.9u 5000u)
Model source and license

FOSSEE eSim team, IIT Bombay
https://github.com/FOSSEE/eSim/tree/master/library/SubcircuitLibrary/lm_741

lm_741.sub, npn_1.lib and pnp_1.lib are supplied in source form under the
GNU GPL v3. See LICENSE. On 25 December 2026, a local path comment was
removed and the closing parenthesis of each transistor model was marked
as a continuation line. Device parameters and model topology are unchanged.
