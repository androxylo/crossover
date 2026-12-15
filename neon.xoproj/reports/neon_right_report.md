# Crossover Development Report — Neon (Tang Band W6-2313 Coaxial)

External passive 2-way crossover design for the Tang Band W6-2313 6.5-inch coaxial driver. Baseline starts from a rudimentary crossover measured in neon.mdat (right speaker, P1 at 21 in / 15 deg inward).

## Current Circuit Description & Best Schematic (`S0021` — `right`, Champion & Active)

**State:** `S0021` — Add 0.22uF Audyn bypass cap onto W_LP.C1 (22 + 6.2 + 0.22 = 28.42uF) _(status: Active)_

**Way `tweeter`:**
```text
AMP+--[2R]--[10.1uF]--T1--[4R]--T2-- TWEETER(+)
  T1 (T_HP -> GND): 0.27mH
  T2 (T_R_SHUNT -> GND): 15R
```

**Way `woofer`:**
```text
AMP+--[1mH]--T1--T2-- WOOFER(+)
  T1 (W_LP -> GND): 28.42uF
  T2 (W_ZOB -> GND): 4.3R+22uF
```

Tweeter (normal): 2.0R series resistor -&gt; 2nd-order high-pass \[10.1uF series -&gt; 0.27mH (0.25R DCR) shunt\] -&gt; 4.0R series resistor -&gt; 15R shunt resistor. Nominal T_HP electrical -3 dB ~= 3.20 kHz into 3.6R Re (approximation; X10 simulation uses impedance model).
Woofer (normal): 2nd-order low-pass \[1.0mH (0.51R DCR) series -&gt; 28.42uF shunt\] -&gt; Zobel \[4.3R + 22uF shunt; corner ~= 1.68 kHz (approximation)\]. Nominal W_LP electrical -3 dB ~= 863 Hz into 3.6R Re (approximation; X10 simulation uses impedance model).

## Project Overview

**Summary:** Project 'Neon (Tang Band W6-2313 Coaxial)' (21 states, 34 measurements, 34 stale digests); active L=S0001 R=S0021; champion L=none R=S0021.

- **Project slug:** `neon`
- **Focus side / state:** `right` / `S0021` (Add 0.22uF Audyn bypass cap onto W_LP.C1 (22 + 6.2 + 0.22 = 28.42uF))
- **States:** 21 | **Measurements:** 34 | **Stale digests:** 34
- **Measurement mic:** Dayton Audio iMM-6
- **Target crossovers:** `X1` (woofer ↔ tweeter @ 3000 Hz, min null 20 dB)
- **Drivers:**
  - `tweeter`: Tang Band W6-2313 (1-inch coaxial Al/Mg dome tweeter) — 4.0 Ω nom (Re=3.60 Ω, fs=800 Hz, 88.0 dB)
  - `woofer`: Tang Band W6-2313 (6.5-inch woofer) — 4.0 Ω nom (Re=3.60 Ω, fs=50 Hz, 87.0 dB)
- **Mic positions:**
  - `LP`: Normal listening position, 35 in (0.889 m)
  - `P1`: 21 in (0.533 m), 15 deg inward toward listening position

## Acoustic & Electrical Curves

### Naked Driver Responses (Unfiltered)

![Naked Driver Responses (Unfiltered)](charts/neon_right_naked_drivers.svg)

### Iteration Progression (Baseline to Latest, Normalized)

![Iteration Progression (Baseline to Latest, Normalized)](charts/neon_right_progression.svg)

### Simulated Electrical Transfer

![Simulated Electrical Transfer](charts/neon_right_electrical_transfer.svg)

### Simulated Input Impedance & EPDR

![Simulated Input Impedance & EPDR](charts/neon_right_impedance.svg)

## Step-by-Step Build & Design Log (`right` side)

### Step 1 — `S0002`: Rudimentary baseline crossover (right) (2026-12-12)

- **Rationale:** Initial bench crossover on Tang Band W6-2313 measured in neon.mdat: 1st-order 0.6 mH woofer LP; 1.2R + 2nd-order 10.1uF/0.13mH tweeter HP + 4.3R series, normal polarity.
- **Measurements:**
  - `M0001` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`embedded`, gated SNR 102.0 dB†, XO 2340 Hz, slopes -10.0/17.9 dB/oct, phase -135.2°†
  - `M0002` (`DriverSolo`, ways `[tweeter]`, pos `P1`) — cal=`embedded`, gated SNR 102.6 dB†
  - `M0003` (`DriverSolo`, ways `[woofer]`, pos `P1`) — cal=`embedded`, gated SNR 85.7 dB†
- **Bench notes & impressions:**
  - `N0001` (2026-12-12): Baseline bench measurement imported from neon.mdat (Dayton iMM-6 at P1: 21 in, 15 deg inward, normal polarity on both drivers). Rudimentary crossover (woofer 0.6 mH 1st-order LP; tweeter 1.2R -&gt; 10.1uF/0.13mH 2nd-order HP -&gt; 4.3R) crosses acoustically at 2340 Hz with asymmetric slopes (-10.0 / +17.9 dB/oct), 7.0 mm coaxial offset, -135 deg phase cancellation dip (-6.5 to -9.1 dB across 1.8-2.3 kHz), +7.9 dB hot tweeter shelf in B4, underdamped HP peak near 4.3-5.0 kHz, and low simulated Z_min = 2.63 Ohm @ 4305 Hz (EPDR 1.46 Ohm).

### Step 2 — `S0003`: Add 8R shunt across tweeter (forms 4.3R/8R L-pad after HP) (2026-12-12)

- **Parent state:** `S0002`
- **Rationale:** Convert post-HP 4.3R series resistor into a 4.3R/8R L-pad across the tweeter to tame the +7.6 dB tweeter sensitivity surplus and damp the underdamped 10.1uF/0.13mH HP filter.
- **Change:** added tweeter.T_R_SHUNT
- **Hypothesis:** Adding 8R shunt across the tweeter reduces tweeter passband level by ~2.4 dB (B4/B5), damps the underdamped HP hump near 4-5 kHz, and raises Z_min from 2.63 to 2.82 Ohm.
- **Expected:** level_mean_db Down @ 6000–10000 Hz (-2.4 dB)
- **Measurements:**
  - `M0007` (`DriverSolo`, ways `[tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 800–12000 Hz (SNR 68.2 dB), gated SNR 81.5 dB†
  - `M0008` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 69.6 dB), gated SNR 76.5 dB†, null 1.6 dB @ 4795 Hz†
  - `M0009` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 67.1 dB), gated SNR 73.1 dB†
- **Verdict (`C0001` vs `S0002`):** `Improved` (Low) — M0001 (S0002) -&gt; M0009 (S0003) \[Summed, P1\]: verdict=Improved, confidence=Low; 8 significant delta(s), 0 anomaly(ies).
- **Bench notes & impressions:**
  - `N0004` (2026-12-12): Captured right tweeter solo M0007 on S0003 (1.2R -&gt; 10.1uF/0.13mH HP -&gt; 4.3R series + 8R shunt L-pad, normal polarity, UMIK-1 0 deg cal 7211809.txt at P1, D11 &gt;= 800 Hz floor). Two-pass capture: Pass 1 62.1 dB SNR / 0.035% THD, Pass 2 68.2 dB SNR (align +0.022 samples, 1.08 dB RMS agreement), gated SNR 81.5 dB. Ref level dropped from -28.34 dB (naked M0006) to -34.13 dB (-5.79 dB, now within 1.85 dB of naked woofer M0005 -35.98 dB); acoustic f6_low = 2487 Hz. Acoustic-ratio impedance fit (M0006+M0007, 0.92 dB RMS) revealed the W6-2313 tweeter actually presents ~6.5-8.2 Ohm across 3-19 kHz (Re ~ 4.4 Ohm, fs ~ 886 Hz), explaining both the -5.79 dB attenuation (vs -7.28 dB into 3.6 Ohm) and the remaining underdamped HP hump near 4.26-5.08 kHz (filter sees ~7.9 Ohm vs Z0 = sqrt(0.13mH/10.1uF) = 3.59 Ohm).
  - `N0005` (2026-12-12): Captured M0008 on S0003 with both drivers connected and tweeter inverted (Pass 1 61.0 dB SNR / 0.17% THD, Pass 2 69.6 dB SNR, gated SNR 76.5 dB, UMIK-1 0 deg cal 7211809.txt). Confirmed prediction: with S0003's 1st-order LP / 2nd-order HP, inverted tweeter sums constructively across 2.0-2.6 kHz (-32.6 dB @ 2560 Hz, filling the baseline -9 dB hole) with tweeter shelf now matching woofer passband (-34 to -36 dB across 7.8-12 kHz), leaving only the underdamped 4.3-5.0 kHz HP hump. What-if optimization against M0005/M0006 + fitted tweeter Z(f) found that upgrading to 2nd-order woofer LP (0.6mH / 10uF) + 3rd-order tweeter HP (4.7uF / 0.47mH / 10.1uF) + L-pad (removing 1.2R pre-filter resistor), NORMAL polarity, aligns acoustic phase at ~1.9 kHz for a -30.2 dB null (with existing 4.3R/8R L-pad) or -35.3 dB null @ 1908 Hz (with 4.7R/6.8R L-pad) while raising Z_min from 2.63 to 3.41 Ohm.
  - `N0006` (2026-12-13): Captured M0009 summed on S0003 with tweeter back to normal polarity (Pass 1 58.6 dB SNR / 0.16% THD, Pass 2 67.1 dB SNR, gated SNR 73.1 dB). Null test M0008 (inverted) vs M0009 (normal) confirmed inverted design polarity: normal polarity cancels by -12.8 dB relative to inverted across the crossover. Iteration verdict C0001 (S0002 -&gt; S0003): IMPROVED across all bands — B4 tweeter shelf dropped from +7.89 dB to +2.87 dB (-5.03 dB, RMS 7.93 -&gt; 3.08 dB), B5 air RMS 4.35 -&gt; 1.51 dB (72.9% in tolerance), B3 crossover RMS 5.53 -&gt; 3.98 dB. Next goal: move to a phase-aligned 2nd-order LP + 3rd-order HP (normal polarity) around ~1.9 kHz to push reverse null from -12.8 dB past -25 to -35 dB.

### Step 3 — `S0004`: Add 9.2uF shunt cap on woofer (2nd-order LP 0.6mH / 9.2uF) (2026-12-13)

- **Parent state:** `S0003`
- **Rationale:** Single-variable step upgrading woofer from 1st-order (0.6mH) to 2nd-order LP (0.6mH / 9.2uF) with tweeter chain unchanged so we can isolate woofer slope/phase effect and refine the woofer impedance model.
- **Change:** set woofer.W_LP.order; replaced woofer.W_LP
- **Hypothesis:** Adding 9.2uF shunt cap steepens woofer rolloff above ~2.1 kHz, lowers acoustic crossover frequency, reduces woofer upper-band bleed into B3/B4, and shifts woofer phase by ~-90 deg across the crossover.
- **Expected:** dev_rms_db NotWorse @ 1500–6000 Hz
- **Measurements:**
  - `M0010` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 71.2 dB), gated SNR 76.1 dB†
  - `M0011` (`DriverSolo`, ways `[woofer]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 65.6 dB), gated SNR 65.7 dB†
- **Verdict (`C0002` vs `S0003`):** `Regressed` (Low) — M0009 (S0003) -&gt; M0010 (S0004) \[Summed, P1\]: verdict=Regressed, confidence=Low; 4 significant delta(s), 1 anomaly(ies).
- **Bench notes & impressions:**
  - `N0007` (2026-12-13): Single-variable test S0004: added 9.2uF shunt cap across woofer (0.6mH/9.2uF 2nd-order LP, tweeter chain unchanged). Captured M0010 summed (Pass 1 61.3 dB SNR / 0.32% THD, Pass 2 71.2 dB SNR, Pass 1/2 RMS 0.52 dB). Major physical discovery: B3 jumped +7.64 dB with a sharp +10 dB peak at 2752 Hz (-25.26 dB vs -35.5 dB passband), which acoustic-ratio woofer impedance estimation (M0005 + M0003, fit RMS 1.39 dB) explained cleanly — the W6-2313 woofer has ~0.71 mH real voice-coil inductance (not the datasheet 0.02 mH!), so 0.6mH \|\| 0.71mH resonated with 9.2uF near 2.8 kHz. Next: capture S0004 woofer solo (disconnect tweeter briefly) to nail woofer Le/R2 to &lt;0.5 dB, then add a woofer Zobel (~4.7R + 27uF) and upgrade tweeter HP to 3rd-order (4.7uF/0.47mH/10.1uF + existing 4.3R/8R L-pad, remove 1.2R), which what-if predicts will deliver a -32.3 dB null @ 2030 Hz (XO 2035 Hz, Z_min 3.39 Ohm).
  - `N0008` (2026-12-13): Captured right woofer solo M0011 on S0004 (0.6mH / 9.2uF 2nd-order LP, Pass 1 55.6 dB SNR / 0.60% THD, Pass 2 65.6 dB SNR, Pass 1/2 RMS 0.84 dB, align +0.090 samples). Directly confirmed the +7.4 dB inductive LC resonance peak at 2348 Hz (-28.62 dB vs -36.0 dB passband), with steep rolloff above 3 kHz (-27 dB at 5.6 kHz, -46 dB at 10 kHz — crushing the 12 kHz cone breakup). Refitted woofer impedance Z(f) from M0005+M0011 (fit RMS improved 1.39 -&gt; 1.10 dB; high voice-coil inductance L2 ~ 0.97 mH). Locked design constraint: ALWAYS KEEP the 1.2R pre-LC resistor on the tweeter (T_R1) to tame tweeter resonances. Updated what-if roadmap keeping T_R1=1.2R: Step 1 add woofer Zobel (~4.7-5.6R + 22-33uF -&gt; kills 2.35 kHz peak, predicts -21.8 dB null @ 2358 Hz); Step 2 upgrade tweeter HP to 3rd-order (4.7uF / 0.39-0.47mH / 10.1uF + existing 1.2R pre-LC &amp; 4.3R/8R L-pad, normal polarity -&gt; predicts -29.7 to -33.8 dB null @ 2.0-2.2 kHz with Z_min = 4.07 Ohm).

### Step 4 — `S0005`: Add 4.3R + 22uF Zobel across woofer to damp 2.35 kHz LC peak (2026-12-13)

- **Parent state:** `S0004`
- **Rationale:** Compensate the W6-2313 woofer's high voice-coil inductance (~0.97 mH) with a 4.3R + 22uF Zobel across the woofer terminals so the 0.6mH/9.2uF 2nd-order LP sees a flat resistive load instead of ringing by +7.4 dB at 2.35 kHz.
- **Change:** added woofer.W_ZOB
- **Hypothesis:** Adding 4.3R + 22uF Zobel across the woofer flattens the +7.4 dB resonant peak at 2348 Hz, drops B3 by ~3-4 dB, and aligns woofer phase for a much deeper reverse-polarity null (~-21 dB) when tweeter is reconnected.
- **Expected:** level_mean_db Down @ 1500–6000 Hz (-3.5 dB)
- **Measurements:**
  - `M0012` (`DriverSolo`, ways `[woofer]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 59.3 dB), gated SNR 61.7 dB†
  - `M0013` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 69.1 dB), gated SNR 73.7 dB†
  - `M0014` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.5 dB), gated SNR 72.8 dB†, null -10.1 dB @ 2332 Hz†
- **Verdict (`C0003` vs `S0004`):** `Regressed` (Medium) — M0011 (S0004) -&gt; M0012 (S0005) \[DriverSolo, P1\]: verdict=Regressed, confidence=Medium; 7 significant delta(s), 0 anomaly(ies).
- **Verdict (`C0004` vs `S0004`):** `Improved` (Medium) — M0010 (S0004) -&gt; M0013 (S0005) \[Summed, P1\]: verdict=Improved, confidence=Medium; 4 significant delta(s), 0 anomaly(ies).
- **Bench notes & impressions:**
  - `N0009` (2026-12-13): Added 4.3R + 22uF Zobel across right woofer (S0005: 0.6mH/9.2uF + Zobel 4.3R/22uF) and captured woofer solo M0012 (Pass 1 51.0 dB SNR, Pass 2 59.3 dB SNR, Pass 1/2 RMS 0.56 dB). Textbook result: the +7.4 dB LC resonance peak at 2348 Hz dropped by -12.87 dB (-28.14 -&gt; -41.01 dB, clean -6 dB corner around 2.1 kHz) with smooth ~18 dB/oct acoustic rolloff (-30 dB @ 5.6 kHz, -47 dB @ 10 kHz). Refitted woofer impedance Z(f) across 278 obs (fit RMS improved 1.10 -&gt; 0.96 dB; S0005 residual only 0.62 dB RMS, flagged_mismatch=false!). What-if now predicts S0005 as-is (just plugging existing tweeter back in) will hit -25.8 dB reverse null @ 2387 Hz (XO 2394 Hz); upgrading tweeter HP to 3rd-order (5.6uF / 0.47mH / 10.1uF, KEEPING 1.2R pre-LC &amp; 4.3R/8R L-pad) pushes null to -28.7 dB @ 1975 Hz, flattens B4 by -2.2 dB, and raises Z_min from 2.66 to 4.01 Ohm.
  - `N0010` (2026-12-13): Captured M0013 summed on S0005 (tweeter normal polarity; Pass 1 60.2 dB SNR / 0.26% THD, Pass 2 69.1 dB SNR, Pass 1/2 RMS 0.39 dB, gated SNR 73.7 dB). Verdict S0004 -&gt; S0005: IMPROVED (Medium confidence, 0 anomalies). Major convergence: B2 mean +0.54 dB / RMS 1.75 dB, B3 crossover mean -0.37 dB / RMS 2.01 dB (down from 5.53 dB RMS on baseline S0002 — flat across 1.6-2.8 kHz: -34.9 / -35.0 / -34.0 dB!), B4 tweeter passband mean -0.97 dB / RMS 1.56 dB (down from +7.89 dB on S0002). Model accuracy validated: what-if predicted B2 +0.96 dB (measured +0.97 dB), B3 -3.78 dB (measured -3.55 dB), B4 -0.05 dB (measured 0.00 dB) — within 0.01-0.23 dB of physical reality! Next: invert tweeter polarity on S0005 to measure live reverse-polarity null (predicted -25.8 dB @ 2387 Hz).
  - `N0011` (2026-12-13): Captured S0005 reverse-polarity null test M0014 (tweeter inverted; Pass 1 59.1 dB SNR / 0.27% THD, Pass 2 68.5 dB SNR, Pass 1/2 RMS 0.56 dB). Null test (M0014 vs M0013): centered normal-polarity null at 2332 Hz (within 55 Hz of 2387 Hz prediction!), depth = -10.1 dB (equiv phase error = 34.5 deg; broad -8.7 to -10.1 dB trough across 2.18-2.87 kHz). Promoted S0005 to current right-side CHAMPION (B2 +0.54 dB / 1.75 dB RMS, B3 -0.37 dB / 2.01 dB RMS, B4 -0.97 dB / 1.56 dB RMS). Physical diagnosis of remaining 34.5 deg phase error: woofer (0.6mH/9.2uF + Zobel) now rolls off at ~3rd-order acoustic (~18 dB/oct) while tweeter is still on the 2nd-order underdamped HP (10.1uF/0.13mH), leaving ~35 deg insufficient tweeter phase lead + 4.3-5.0 kHz hump + Z_min 2.66 Ohm. Next step (S0006): upgrade tweeter HP to 3rd-order (keeping 1.2R pre-LC &amp; 4.3R/8R L-pad) to close the remaining 34.5 deg phase gap to &lt; 5 deg for a deep -25 to -35 dB V-notch null and raise Z_min &gt; 4.0 Ohm.

### Step 5 — `S0006`: Swap tweeter shunt inductor L1 from 0.13mH to 0.18mH (staying 2nd-order) (2026-12-13)

- **Parent state:** `S0005`
- **Rationale:** Single-variable step staying 2nd-order (keeping 1.2R pre-LC resistor): increase tweeter HP shunt inductor from 0.13mH to 0.18mH to lower tweeter HP corner, damp the 4.3-5.0 kHz peak, raise Z_min, and move phase closer to a deep null.
- **Change:** tweeter.T_HP.L1 0.13mH -&gt; 0.18mH
- **Hypothesis:** Increasing T_HP.L1 from 0.13mH to 0.18mH lowers the tweeter HP cutoff, shifts crossover lower toward ~2.1-2.2 kHz, deepens the reverse-polarity null, and improves Z_min.
- **Expected:** null_depth_db Down @ 1500–6000 Hz
- **Measurements:**
  - `M0015` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.1 dB), gated SNR 74.2 dB†
- **Bench notes & impressions:**
  - `N0012` (2026-12-13): Single-variable 2nd-order step S0006: swapped tweeter shunt L1 0.13mH -&gt; 0.18mH (keeping 1.2R pre-LC, 10.1uF, 4.3R/8R L-pad, woofer unchanged; tweeter still inverted). Captured reverse-null M0015 (Pass 1 59.5 dB SNR / 0.30% THD, Pass 2 68.1 dB SNR, Pass 1/2 RMS 0.49 dB). Comparing M0015 vs M0014 empirically nailed the sign of the phase offset: increasing L1 (less tweeter phase lead) moved the null trough slightly shallower (-44.5 -&gt; -43.4 dB @ 2184 Hz, and +4.8/+5.1 dB shallower at 2.5-2.9 kHz), matching what-if's direction (-25.8 -&gt; -19.6 dB) while raising Z_min from 2.66 -&gt; 3.17 Ohm. Pure 2nd-order what-if sweep confirms the exact fix while staying 2nd-order: increase woofer shunt C1 from 9.2uF -&gt; ~12uF (e.g. parallel +2.7-3.3uF with existing 9.2uF) to add woofer phase lag -&gt; predicts -36.1 dB null @ 2159 Hz (XO 2167 Hz), and/or reduce tweeter C1 10.1uF -&gt; 6.8-8.2uF (also raises Z_min to 3.6-4.0 Ohm).

### Step 6 — `S0007`: Swap woofer shunt cap C1 from 9.2uF to 13uF (staying 2nd-order, keeping 10.1uF Alumen) (2026-12-13)

- **Parent state:** `S0006`
- **Rationale:** Single-variable 2nd-order step keeping the Jantzen Alumen 10.1uF tweeter cap and 1.2R pre-LC resistor: increase woofer shunt C1 from 9.2uF to 13uF to add woofer phase lag and pull the woofer corner down to lock in phase with the 0.18mH/10.1uF tweeter HP.
- **Change:** woofer.W_LP.C1 9.2uF -&gt; 13uF
- **Hypothesis:** Increasing W_LP.C1 from 9.2uF to 13uF aligns woofer and tweeter acoustic phase around ~2.15 kHz and deepens the reverse-polarity null significantly relative to M0015.
- **Expected:** null_depth_db Down @ 1500–6000 Hz
- **Measurements:**
  - `M0016` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 67.9 dB), gated SNR 74.1 dB†
- **Bench notes & impressions:**
  - `N0013` (2026-12-13): S0007 live reverse-polarity null (M0016, W_LP.C1 9.2 -&gt; 13 uF, tweeter inverted, keeping 1.2R pre-LC and Jantzen Alumen 10.1 uF untouched): Pass 1/2 SNR 58.8/67.9 dB, RMS 0.62 dB. Null deepened by 3.06 dB at 2200 Hz (-43.74 -&gt; -46.80 dB; raw min -47.06 dB @ 2215.8 Hz, ~-10.8 dB below M0013), proving increased woofer phase lag moves in the right direction. Crucially, fitting all four live UMIK-1 curves simultaneously (M0013 sum + M0014/M0015/M0016 reverse nulls) revealed the true coaxial acoustic offset of the recessed W6-2313 tweeter dome is tau = +0.062 ms (+21.3 mm behind woofer, vs +0.0203 ms from S0002 sum-only fit). Updated drivers/timing_fits.yaml to +0.062 ms (matching S0005/S0006/S0007 live nulls within ~1 dB). Next single-part step: increase W_LP.L1 from 0.6 mH to ~1.0-1.2 mH (keeping 13 uF, 10.1 uF Alumen, 0.18 mH, 1.2R) - predicted null -25 to -30 dB @ 1750-1800 Hz with Z_min = 3.24 Ohm.

### Step 7 — `S0008`: Increase woofer series L1 from 0.6mH to 1.0mH (2nd-order phase alignment) (2026-12-13)

- **Parent state:** `S0007`
- **Rationale:** Single-part 2nd-order step keeping 13uF woofer shunt, 1.2R tweeter pre-LC, 10.1uF Jantzen Alumen, and 0.18mH tweeter shunt: increase W_LP.L1 from 0.6mH to 1.0mH to add ~24 deg woofer phase lag and align with the recessed coaxial tweeter (+0.062 ms / 21.3 mm) while keeping Z_min = 3.24 Ohm.
- **Change:** woofer.W_LP.L1 0.6mH -&gt; 1.0mH
- **Hypothesis:** Increasing W_LP.L1 from 0.6mH to 1.0mH deepens the reverse-polarity null from ~-11 dB @ 2216 Hz to ~-25 dB @ ~1800 Hz with Z_min = 3.24 Ohm.
- **Measurements:**
  - `M0017` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.4 dB), gated SNR 74.6 dB†
- **Bench notes & impressions:**
  - `N0014` (2026-12-13): S0008 live reverse-polarity null (M0017, W_LP.L1 0.6 -&gt; 1.0 mH, keeping 13 uF woofer shunt, 1.2R pre-LC, 10.1 uF Jantzen Alumen, 0.18 mH tweeter shunt; tweeter inverted): Pass 1/2 SNR 59.7/68.4 dB, Pass 1/2 RMS 0.40 dB. HUGE breakthrough: raw null minimum plunged -7.00 dB from -47.06 dB (M0016) straight down to -54.06 dB @ 1836.5 Hz (-10.4 dB deeper at 1750 Hz, 1/6-oct smoothed -52.92 dB @ 1863 Hz), matching our recalibrated +0.062 ms coaxial offset prediction (1801 Hz) within 35 Hz (1.9%). Both the no-DCR roomfir model and the coil-DCR model agree that adding ~2-3 uF in parallel to W_LP.C1 (13 -&gt; 15-16 uF) deepens the null even further without overshoot and keeps Z_min &gt;= 3.25 Ohm; after locking the null we will raise T_HP.L1 (0.18 -&gt; ~0.27-0.33 mH) to close the ~1.8 kHz underlap between the lowered woofer and the tweeter.

### Step 8 — `S0009`: Increase woofer shunt cap C1 from 13uF to 16uF (and record 0.51R bench L1 DCR) (2026-12-13)

- **Parent state:** `S0008`
- **Rationale:** Single acoustic part change keeping W_LP.L1=1.0mH (recording actual 0.51R bench DCR; final self-wound coil will be &lt;=1.0mH / ~0.25R DCR), 1.2R tweeter pre-LC, 10.1uF Jantzen Alumen, and 0.18mH tweeter shunt: bump W_LP.C1 from 13uF to 16uF to close the remaining ~10-14 deg phase lag.
- **Change:** woofer.W_LP.C1 13uF -&gt; 16uF; replaced woofer.W_LP.L1
- **Hypothesis:** Increasing W_LP.C1 from 13uF to 16uF deepens the reverse-polarity null substantially below M0017 (-54.06 dB @ 1837 Hz) without overshooting zero phase, keeping Z_min &gt;= 3.35 Ohm.
- **Measurements:**
  - `M0018` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.2 dB), gated SNR 73.8 dB†, null -16.9 dB @ 1826 Hz†
  - `M0019` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.0 dB), gated SNR 73.4 dB†
- **Verdict (`C0005` vs `S0005`):** `Regressed` (Low) — M0013 (S0005) -&gt; M0019 (S0009) \[Summed, P1\]: verdict=Regressed, confidence=Low; 3 significant delta(s), 0 anomaly(ies).
- **Bench notes & impressions:**
  - `N0015` (2026-12-13): S0009 live reverse-polarity null (M0018, W_LP.C1 13 -&gt; 16 uF, recording actual W_LP.L1 DCR = 0.51 Ohm; final custom-wound coil target &lt;= 1.0 mH @ ~0.25 Ohm DCR; tweeter still inverted, keeping 1.2R pre-LC and 10.1 uF Jantzen Alumen untouched): Pass 1/2 SNR 58.7/68.2 dB, Pass 1/2 RMS 0.61 dB, 4000 Hz repeatability 0.00 dB vs M0017. MASSIVE null lock-in: 4.5 ms gated curves.csv plunged -3.76 dB to -57.82 dB @ 1836.5 Hz (1/6-oct -55.79 dB), and un-broadened 6.5 ms gated IR (still before first room reflection) hits -65.17 dB @ 1819.3 Hz (-8.0 dB deeper than M0017's -57.18 dB and -21.3 dB deeper than M0015's -43.90 dB; 15 ms window reaches -66.24 dB). Matches our +0.0625 ms / 0.51R DCR model (-65.2 dB) within 0.03 dB! Next: either (A) flip tweeter to normal for M0019 summed check on S0009 to measure exact underlap dip &amp; xo null/verdict, or (B) keep tweeter inverted and raise T_HP.L1 from 0.18 to ~0.27 mH (then +2.2-3.3 uF parallel to Alumen) to fill the ~1.8 kHz underlap and lift Z_min to ~3.67 Ohm (3.43 Ohm on final 0.25R coil), followed by resonance/ringing damping.
  - `N0016` (2026-12-13): S0009 live summed capture (M0019, tweeter back to normal polarity, no part changes): Pass 1/2 SNR 59.4/68.0 dB, Pass 1/2 RMS 0.43 dB. Paired with M0018 reverse-polarity null: official 4.5 ms gated xo null = -16.9 dB @ 1826 Hz (shape=deep_narrow, equiv phase error 16.2 deg vs 34.5 deg on S0005), and un-broadened 6.5 ms anechoic null = -22.52 dB @ 1819.3 Hz (M0018=-65.17 dB vs M0019=-42.65 dB) - smashing the -20 dB target! As predicted, M0019 reveals a clean -3.0 to -3.4 dB underlap dip across 1400-1850 Hz because the woofer (1.0 mH/16 uF) moved down while the tweeter HP (10.1 uF/0.18 mH) stayed high. Early late-decay/ringing scan of M0019 flags stored-energy ridges around ~4.4-5.0 kHz and ~7.5 kHz (late-total = -13.7 dB) to address after locking the crossover sum. Next single-part step: increase T_HP.L1 from 0.18 mH to 0.33 mH (or 0.27-0.39 mH) - keeps the 10.1 uF Jantzen Alumen solo, recovers +3.1 dB at 1.8 kHz to erase the underlap, lifts Z_min to 3.73 Ohm, and holds a -24+ dB null (upgradable to -39 dB with +3.3 uF parallel to Alumen if desired).

### Step 9 — `S0010`: Swap tweeter shunt L1 from 0.18mH (0.18R) to 0.27mH (0.25R) (2026-12-13)

- **Parent state:** `S0009`
- **Rationale:** Single-part swap on tweeter HP keeping 1.2R pre-LC, 10.1uF Jantzen Alumen, and 1.0mH(0.51R)/16uF woofer: swap T_HP.L1 from 0.18mH (0.18R) to 0.27mH (0.25R) (both on-hand coils; user prefers keeping either 0.18mH or 0.27mH in final build while custom-winding woofer L1 &lt;= 1.0mH at ~0.25R DCR). Pulls tweeter HP down to fill the 1.4-1.9 kHz underlap and raises Z_min to ~3.73 Ohm.
- **Change:** replaced tweeter.T_HP.L1
- **Hypothesis:** Swapping T_HP.L1 from 0.18mH to 0.27mH recovers ~+1.5 to +2.1 dB across 1.5-1.8 kHz on M0020 summed while preserving a deep &gt;20 dB reverse-polarity null and raising Z_min from 3.39 to ~3.73 Ohm.
- **Measurements:**
  - `M0020` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 69.0 dB), gated SNR 73.3 dB†
  - `M0021` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 64.4 dB), gated SNR 73.3 dB†, null -14.9 dB @ 1701 Hz†
- **Verdict (`C0006` vs `S0009`):** `Improved` (Medium) — M0019 (S0009) -&gt; M0020 (S0010) \[Summed, P1\]: verdict=Improved, confidence=Medium; 2 significant delta(s), 0 anomaly(ies).
- **Verdict (`C0007` vs `S0005`):** `NoSignificantChange` (Low) — M0013 (S0005) -&gt; M0020 (S0010) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Low; 1 significant delta(s), 0 anomaly(ies).
- **Bench notes & impressions:**
  - `N0017` (2026-12-13): S0010 live summed capture (M0020, T_HP.L1 0.18 mH / 0.18R -&gt; 0.27 mH / 0.25R, keeping 1.2R pre-LC, 10.1 uF Jantzen Alumen solo, 1.0 mH / 0.51R + 16 uF woofer; user prefers keeping either 0.18 or 0.27 mH tweeter coil and custom-winding woofer L1 &lt;= 1.0 mH at ~0.25R DCR): Pass 1/2 SNR 59.4/69.0 dB, Pass 1/2 RMS 0.68 dB. Single-change verdict C0006 (M0019 -&gt; M0020) = Improved (control residual 0.31 dB ok): B3 (1.5-6 kHz) dev_rms dropped 2.48 -&gt; 1.78 dB (-0.69 dB, now flatter than S0005 champion's 2.01 dB!) and level_mean hit -0.04 dB (dead flat!), B4 dev_rms improved 1.39 -&gt; 1.24 dB, B5 improved 4.82 -&gt; 4.55 dB, Z_min jumped to 3.73 Ohm. 1500-2500 Hz recovered +1.34 to +2.49 dB (matching model +1.53/+2.12 dB closely) while 5 kHz hump dropped -1.39 dB vs S0005. Next: flip tweeter to inverted (0 parts changed) for M0021 reverse-polarity null on S0010 to measure exact phase alignment with 0.27 mH, then parallel ~2.2-3.3 uF onto the 10.1 uF Alumen (staying inverted) to close the last ~1.5 dB at 1.4-1.7 kHz and lock in a -30+ dB null.
  - `N0018` (2026-12-13): S0010 live reverse-polarity null (M0021, tweeter inverted, no part changes from M0020): Pass 1/2 SNR 58.6/64.4 dB (Pass 1/2 RMS 2.03 dB warning - watch bench noise). Paired with M0020: official 4.5 ms xo null = -14.9 dB @ 1701 Hz (equiv phase error 20.3 deg; 6.5 ms un-broadened = -15.82 dB @ 1638 Hz, min -55.4 dB). Matches our model prediction that raising T_HP.L1 from 0.18 to 0.27 mH without increasing T_HP.C1 opens phase error by ~6 deg while filling the 1.5-2.5 kHz summed response. User confirmed large parallel cap/resistor inventory for exact values. Next single-part step (keep tweeter inverted): parallel ~3.3 uF across the 10.1 uF Jantzen Alumen (T_HP.C1 -&gt; ~13.4 uF) - fills the last ~1.5 dB dip at 1.4-1.7 kHz (global flattest B3), keeps the Alumen &gt;75% dominant, preserves Z_min = 3.63 Ohm bench / 3.43 Ohm final, and drops the null to -25 to -32 dB (with optional +1.5-2 uF on woofer C1 right after if any remaining phase gap persists).

### Step 10 — `S0011`: Parallel 2.7uF onto 10.1uF Jantzen Alumen (T_HP.C1 -&gt; 12.8uF) (2026-12-13)

- **Parent state:** `S0010`
- **Rationale:** Single-part cap parallel addition keeping the 10.1uF Jantzen Alumen untouched (10.1uF \|\| 2.7uF = 12.8uF), 1.2R pre-LC, 0.27mH (0.25R) tweeter coil, and 1.0mH (0.51R) / 16uF woofer: lowers tweeter HP corner slightly to fill the remaining ~1.5 dB dip at 1.4-1.7 kHz and pull tweeter phase back into alignment with the woofer.
- **Change:** tweeter.T_HP.C1 10.1uF -&gt; 12.8uF
- **Hypothesis:** Increasing T_HP.C1 from 10.1uF to 12.8uF deepens the reverse-polarity null substantially below M0021 (-14.9 dB @ 1701 Hz) toward -24 to -30 dB around ~1460-1600 Hz while keeping Z_min ~3.67 Ohm.
- **Measurements:**
  - `M0022` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 67.0 dB), gated SNR 73.4 dB†
- **Bench notes & impressions:**
  - `N0019` (2026-12-13): S0011 live reverse-polarity null (M0022, T_HP.C1 10.1 -&gt; 12.8 uF = 10.1 Alumen \|\| 2.7 uF, tweeter inverted): Pass 1/2 SNR 58.3/67.0 dB, Pass 1/2 RMS 0.64 dB. CRITICAL empirical finding: null became shallower (-53.2 -&gt; -48.66 dB @ 1567 Hz on 4.5 ms gate; -55.4 -&gt; -50.25 dB @ 1494 Hz on 6.5 ms gate)! This matches roomfir's full Hilbert+fs=800Hz tweeter phase model (S0008 -24.9 -&gt; S0009 -27.8 -&gt; S0010 -22.6 -&gt; S0011 -20.9 dB): pushing T_HP.C1 above 10.1 uF moves XO down into the tweeter's fs ~850 Hz mechanical phase-lead skirt where woofer C1 can no longer match phase. Conversely, keeping the 10.1 uF Jantzen Alumen PURE SOLO on S0010 (0.27 mH / 0.25R) and moving that exact 2.7 uF cap over to woofer W_LP.C1 (16 -&gt; 18.7-19 uF) predicts a bullseye -36.3 dB @ 1565 Hz null on bench 0.51R (Z_min=3.50 Ohm) and -49.6 dB @ 1568 Hz on final 0.25R (Z_min=3.25 Ohm) while preserving S0010's record-flat B3 (dB3 = -0.05 dB)!

### Step 11 — `S0012`: Keep 10.1uF Alumen solo on S0010 and increase woofer C1 16uF -&gt; 18.2uF (2026-12-13)

- **Parent state:** `S0010`
- **Rationale:** Branching from S0010 (10.1uF Jantzen Alumen pure solo, 0.27mH/0.25R tweeter coil, 1.2R pre-LC, 1.0mH/0.51R woofer coil) after S0011 confirmed tweeter C1 &gt; 10.1uF enters the tweeter fs phase skirt: increase woofer W_LP.C1 from 16uF to 18.2uF to close the remaining phase gap with 0.27mH while keeping S0010 record-flat B3 response and Z_min ~3.56 Ohm.
- **Change:** woofer.W_LP.C1 16uF -&gt; 18.2uF
- **Hypothesis:** Increasing W_LP.C1 from 16uF to 18.2uF on S0010 deepens the reverse-polarity null from M0021 (-14.9 dB / -53.2 dB @ 1701 Hz) toward -31 dB around ~1564-1680 Hz while keeping Z_min ~3.56 Ohm.
- **Measurements:**
  - `M0023` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 66.8 dB), gated SNR 75.2 dB†
- **Bench notes & impressions:**
  - `N0020` (2026-12-13): S0012 live reverse-polarity null (M0023, branched from S0010 keeping 10.1 uF Jantzen Alumen pure solo + 0.27 mH / 0.25R tweeter coil + 1.2R pre-LC; woofer W_LP.C1 16 -&gt; 18.2 uF, tweeter inverted): Pass 1/2 SNR 58.7/66.8 dB, Pass 1/2 RMS 1.06 dB. Confirmed exact right direction: null deepened by -2.97 dB at 1600 Hz (4.5 ms min -54.16 dB @ 1660 Hz, ~-16.9 dB below M0020 vs -14.9 dB on S0010; 6.5 ms un-broadened -56.36 dB @ 1658 Hz = -17.61 dB rel M0020 vs -15.54 dB on S0010), closing ~4.1 deg of phase error (~1.86 deg/uF) with ~16 deg still to go. Refined timing_fits.yaml tau to +0.076 ms (matching S0009-S0012 simultaneously). Next single-part step (keep tweeter inverted): bump W_LP.C1 from 18.2 -&gt; ~22 uF (+3.8-4.0 uF parallel) - predicted -33 to -43 dB bullseye null @ ~1525 Hz with zero change to S0010's flat B3 (-0.04 dB). Follow-up option right after: trim W_ZOB.C from 22 -&gt; 15 uF (keeping 4.3R) to lift final 0.25R-coil Z_min from 3.04 up to 3.40 Ohm while holding a -31 to -37 dB null @ ~1600 Hz!

### Step 12 — `S0013`: Swap woofer C1 from 18.2uF to single Audyn 22uF base cap (2026-12-13)

- **Parent state:** `S0012`
- **Rationale:** Single-part swap on woofer LP keeping 10.1uF Jantzen Alumen pure solo, 0.27mH (0.25R) tweeter coil, 1.2R pre-LC, and 1.0mH (0.51R) woofer coil: install single high-quality Audyn 22uF on W_LP.C1 (new base cap constraint &gt;= 22uF; paralleling on top allowed if needed) to close the remaining phase gap from S0012 (-17.6 dB) and lock in a &gt;25-35 dB reverse-polarity null.
- **Change:** woofer.W_LP.C1 18.2uF -&gt; 22uF
- **Hypothesis:** Increasing W_LP.C1 from 18.2uF to 22uF deepens the reverse-polarity null substantially below M0023 (-17.6 dB / -56.4 dB @ 1658 Hz) toward -30+ dB around ~1525-1600 Hz while keeping S0010 flat B3 response.
- **Measurements:**
  - `M0024` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 67.9 dB), gated SNR 73.7 dB†, null -21.8 dB @ 1613 Hz†
  - `M0025` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.4 dB), gated SNR 73.5 dB†
- **Verdict (`C0008` vs `S0010`):** `Improved` (Medium) — M0020 (S0010) -&gt; M0025 (S0013) \[Summed, P1\]: verdict=Improved, confidence=Medium; 2 significant delta(s), 0 anomaly(ies).
- **Verdict (`C0009` vs `S0005`):** `NoSignificantChange` (Low) — M0013 (S0005) -&gt; M0025 (S0013) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Low; 0 significant delta(s), 0 anomaly(ies).
- **Bench notes & impressions:**
  - `N0021` (2026-12-13): S0013 live reverse-polarity null (M0024, installed single high-quality Audyn 22 uF on W_LP.C1 \[locked &gt;= 22 uF base cap\], keeping 10.1 uF Jantzen Alumen pure solo, 0.27 mH / 0.25R tweeter coil, 1.2R pre-LC, 1.0 mH / 0.51R woofer coil, tweeter inverted): Pass 1/2 SNR 58.6/67.9 dB, Pass 1/2 RMS 0.49 dB. HUGE MILESTONE - SMASHED THE -20 dB TARGET ON STANDARD 4.5 ms GATE: raw null plunged -4.86 dB (-5.63 dB at 1600 Hz!) to -59.02 dB @ 1612.7 Hz (-22.39 dB rel M0020 summed; 6.5 ms un-broadened -59.45 dB @ 1646.5 Hz = -20.91 dB rel M0020)! Both the 10.1 uF Alumen AND 22 uF Audyn now run 100% pure solo with the on-hand 0.27 mH tweeter coil. Only minor electrical caveat on final 0.25R custom woofer coil: with 22 uF Zobel cap, Z_min dips to 3.04 Ohm (3.29 Ohm bench). Trimming W_ZOB.C from 22 uF -&gt; 12-15 uF (keeping 4.3R Zobel resistor and keeping Audyn 22 uF + Alumen 10.1 uF pure solo) lifts final Z_min to 3.40-3.62 Ohm (3.64-3.86 Ohm bench) while deepening the final-coil null to -36.6 to -37.1 dB @ 1609-1653 Hz!
  - `N0022` (2026-12-13): S0013 PROMOTED TO RIGHT-SIDE CHAMPION! Live summed capture M0025 (normal polarity, keeping Audyn 22 uF + Jantzen Zobel 22 uF + 4.3R + pure solo 10.1 uF Jantzen Alumen + on-hand 0.27 mH / 0.25R tweeter coil + 1.2R pre-LC): Pass 1/2 SNR 59.2/68.4 dB, Pass 1/2 RMS 0.41 dB. Official xo null (M0024 vs M0025) = -21.8 dB @ 1613.0 Hz (shape=deep_narrow, equiv phase error 9.3 deg, MEETS_TARGET=TRUE - first state to pass the -20 dB target!). Single-change verdict C0008 (M0020 -&gt; M0025) = Improved (control band residual 0.16 dB ok). Phase 2 CSD ringing &amp; resonance audit on M0025 (4.5 ms gated, compared against S0005, M0005 naked woofer, M0006 naked tweeter) identified two primary targets: (1) 3059 Hz &amp; 6264 Hz ringing ridges (-15.2 / -14.1 dB @ 2 ms vs -24.9 / -22.2 dB naked tweeter) sitting right on T_HP's 3047 Hz LC resonance (10.1 uF / 0.27 mH, +1.09 dB electrical peaking) - damped cleanly by increasing T_R1 from 1.2R -&gt; 1.5-1.8R (optionally shifting 0.6R from T_R2 4.3 -&gt; 3.6R); (2) 5.0 kHz coaxial horn peak (-31.7 dB, +3.5-4 dB above passband) - damped cleanly with a 5 kHz parallel RLC notch (e.g. 3.3R \|\| 0.13 mH \|\| 7.8 uF using on-hand 0.13 mH coil). Woofer 9-12 kHz cone breakup is already buried -39 dB below tweeter.

### Step 13 — `S0014`: Increase T_R1 1.2R-&gt;2.0R (soldered) and trim T_R2 4.3R-&gt;4.0R to damp 3kHz/6kHz LC ringing (2026-12-14)

- **Parent state:** `S0013`
- **Rationale:** Two coordinated tweeter resistor changes: solder 2.0R pre-LC resistor (T_R1 1.2R-&gt;2.0R) to damp the 3.06 kHz and 6.26 kHz T_HP LC resonance ridges identified in M0025 CSD audit, while trimming post-LC series resistor T_R2 4.3R-&gt;4.0R to preserve tweeter passband level. Soldered parts now locked: T_R1=2.0R, T_HP.C1&gt;=10.1uF (Alumen base), T_HP.L1=0.27mH (0.25R), W_LP.C1&gt;=22uF (Audyn base), W_ZOB=4.3R + &gt;=22uF (Jantzen base). Floating/tunable: T_R_SHUNT (8R), W_LP.L1 (bench 1.0mH/0.51R -&gt; final custom hand-wound &lt;=1.0mH low-DCR), plus parallel add-on caps.
- **Change:** tweeter.T_R1.R 1.2R -&gt; 2.0R; tweeter.T_R2.R 4.3R -&gt; 4.0R
- **Hypothesis:** Raising T_R1 from 1.2R to 2.0R damps the T_HP 3.05 kHz electrical peaking and suppresses 3.06 kHz / 6.26 kHz CSD ringing, while trimming T_R2 4.3R-&gt;4.0R keeps tweeter B4/B5 level balanced and maintains deep phase alignment around 1.6 kHz.
- **Measurements:**
  - `M0026` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 66.6 dB), gated SNR 69.8 dB†
- **Verdict (`C0010` vs `S0013`):** `Regressed` (Medium) — M0025 (S0013) -&gt; M0026 (S0014) \[Summed, P1\]: verdict=Regressed, confidence=Medium; 6 significant delta(s), 0 anomaly(ies).
- **Bench notes & impressions:**
  - `N0023` (2026-12-14): Captured S0014 live summed M0026 (T_R1 soldered 1.2R-&gt;2.0R, T_R2 4.3R-&gt;4.0R, normal polarity, UMIK-1 0 deg cal 7211809.txt at P1, two-pass 20-20k 2s + 750-12k 4s: Pass 1 SNR 58.2 dB / 0.29% THD, Pass 2 SNR 66.6 dB, gated SNR 69.8 dB, B2 control residual 0.33 dB ok). CSD damping audit confirmed T_R1=2.0R worked as intended: electrical T_HP peaking dropped from +1.09 dB to +0.37 dB, cutting late CSD ringing across 3.5-8 kHz by 3.3-5.5 dB (6264 Hz @ 1.5 ms: -11.8 -&gt; -16.3 dB; 8000 Hz @ 1.5 ms: -10.8 -&gt; -16.3 dB; 3500 Hz @ 2.0 ms: -15.0 -&gt; -19.5 dB; 5050 Hz @ 2.0 ms: -20.2 -&gt; -24.6 dB; 6264 Hz dropped out of top CSD ridges). Verdict C0010 vs S0013 (M0025): Regressed solely due to -1.15 to -1.26 dB broadband tweeter attenuation (B3 -0.74 -&gt; -1.89 dB, B4 -1.30 -&gt; -2.56 dB, B5 -4.50 -&gt; -5.65 dB) because +0.8R pre-LC attenuates more than -0.3R post-LC restores. Locked soldered hardware recorded: T_R1=2.0R, T_HP.C1&gt;=10.1uF (Alumen), T_HP.L1=0.27mH (0.25R), W_LP.C1&gt;=22uF (Audyn), W_ZOB=4.3R + &gt;=22uF (Jantzen); floating/tunable: T_R_SHUNT (8R), W_LP.L1 (bench 1.0mH/0.51R -&gt; custom hand-wound &lt;=1.0mH @ ~0.25R). Constrained what-if optimization (both roomfir xo what-if and anchored complex model) found the exact final sweet spot with zero parallel add-on caps: hand-wound W_LP.L1 = 0.75-0.80 mH (~0.25R DCR, start winding at ~0.85 mH and unwind to dial null) + floating T_R_SHUNT = 15-18R (predicts -39 dB null @ 1613-1617 Hz, restores tweeter level cleanly, keeps T_HP damped at +0.60-0.66 dB). Immediate bench test before winding: swap floating T_R_SHUNT 8R -&gt; 15R or 18R on current 1.0mH coil to restore B3/B4 tweeter level and verify CSD stays clean.

### Step 14 — `S0015`: Swap floating tweeter L-pad shunt T_R_SHUNT from 8R to 15R (2026-12-14)

- **Parent state:** `S0014`
- **Rationale:** Single-variable step on S0014 (keeping soldered T_R1=2.0R, T_R2=4.0R, T_HP=10.1uF/0.27mH, W_LP=1.0mH/22uF, W_ZOB=4.3R/22uF): raise floating T_R_SHUNT from 8R to 15R to recover the -1.2 dB tweeter level drop caused by raising T_R1 to 2.0R while retaining the 3.3-5.5 dB CSD ringing reduction across 3.5-8 kHz.
- **Change:** tweeter.T_R_SHUNT.R 8R -&gt; 15R
- **Hypothesis:** Raising T_R_SHUNT from 8R to 15R lifts tweeter B3/B4/B5 by ~+1.2-1.3 dB (restoring B4 back to S0013 level ~-1.3 dB and improving B3 mean) while preserving the damped T_HP response (+0.60 dB electrical peaking vs S0013 +1.09 dB) and clean CSD decay.
- **Measurements:**
  - `M0027` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.9 dB), gated SNR 75.6 dB†
  - `M0028` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.4 dB), gated SNR 75.8 dB†, null -18.6 dB @ 1575 Hz†
- **Verdict (`C0011` vs `S0014`):** `Improved` (Medium) — M0026 (S0014) -&gt; M0027 (S0015) \[Summed, P1\]: verdict=Improved, confidence=Medium; 6 significant delta(s), 0 anomaly(ies).
- **Verdict (`C0012` vs `S0013`):** `NoSignificantChange` (Medium) — M0025 (S0013) -&gt; M0027 (S0015) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Medium; 0 significant delta(s), 0 anomaly(ies).
- **Bench notes & impressions:**
  - `N0024` (2026-12-14): Captured S0015 live summed M0027 (single-variable floating T_R_SHUNT 8R -&gt; 15R on S0014, keeping soldered T_R1=2.0R, T_R2=4.0R, T_HP=10.1uF/0.27mH, W_LP=1.0mH(0.51R)/22uF, W_ZOB=4.3R/22uF; normal polarity, UMIK-1 0 deg cal 7211809.txt at P1): Pass 1 SNR 59.8 dB / 0.25% THD (0 clips), Pass 2 XO detail SNR 68.9 dB (Pass 1/2 RMS 0.69 dB), gated SNR 75.6 dB. Verdict C0011 (S0014 -&gt; S0015): IMPROVED (Medium confidence, 6/6 significant improvements, B2 control residual 0.17 dB ok): B3 +1.02 dB (RMS 2.35 -&gt; 1.92 dB), B4 +1.16 dB (RMS 2.52 -&gt; 1.54 dB), B5 +1.20 dB (RMS 5.56 -&gt; 4.39 dB), f6_high 18511 Hz. Matched champion S0013 (C0012: all bands within 0.13 dB, B2/B3/B5 RMS slightly cleaner, 1600 Hz XO +0.96 dB fuller) while delivering dramatic CSD ringing suppression vs S0013: 5050 Hz -6.8/-5.8 dB cleaner (@1.5/2.0 ms), 6264 Hz -5.5/-6.1 dB cleaner (-20.5 dB @ 2.0 ms, matching naked tweeter), 8000 Hz -5.3/-2.6 dB cleaner, 3059 Hz -0.8/-0.9 dB cleaner, 3500 Hz -2.3 dB cleaner @ 2.0 ms. Holding S0013 as champion until live reverse-polarity null &gt;= 20 dB is confirmed: either flip tweeter polarity now to check S0015 bench null (predicted ~-16 to -18 dB on 1.0mH/0.51R bench coil), or wind the custom low-DCR woofer coil starting around ~0.85 mH and unwind toward ~0.75 mH (~0.25R DCR), which predicts a -39.2 dB null @ 1617 Hz with S0015's exact 15R shunt and zero parallel add-on caps.
  - `N0025` (2026-12-14): Captured S0015 live reverse-polarity null M0028 (tweeter inverted, bench 1.0mH/0.51R coil, T_R1=2.0R, T_R2=4.0R, T_R_SHUNT=15R): Pass 1 SNR 58.8 dB / 0.26% THD, Pass 2 XO detail SNR 68.4 dB (Pass 1/2 RMS 0.57 dB), gated SNR 75.8 dB. Official xo null (M0028 vs M0027) = -18.6 dB @ 1575.0 Hz (shape=deep_narrow, equiv phase error 13.4 deg, meets_target=false — only 1.4 dB shy of -20 dB target on the high-DCR 1.0mH bench coil, matching prediction within 0.4 dB!). Jointly anchoring the phase model to BOTH live null pairs (S0013 -21.8 dB @ 1613 Hz and S0015 -18.6 dB @ 1575 Hz) nails the exact custom hand-wound woofer coil target (keeping ALL soldered caps 100% pure solo — do NOT parallel onto 10.1uF Alumen as it re-introduces T_HP peaking): start winding low-DCR (~0.25R) W_LP.L1 at 0.90 mH (predicts ~-25 dB null immediately) and unwind in ~0.05 mH steps toward 0.78-0.85 mH to hit the -28 to -39 dB null sweet spot @ ~1600 Hz (Z_min ~3.00 Ohm). Optional final floating T_R_SHUNT trim 15R -&gt; 18-22R after low-DCR coil raises woofer B2 by ~+0.8 dB.

### Step 15 — `S0016`: Series bench coil probe W_LP.L1 = 0.6mH + 0.18mH (0.78mH) to bracket null phase (2026-12-14)

- **Parent state:** `S0015`
- **Rationale:** Diagnostic L-sweep step before hand-winding the final woofer coil: wire 0.6mH + 0.18mH in series (0.78mH, ~0.55R estimated bench DCR) on S0015 with tweeter inverted to directly measure the live null depth and center frequency at 0.78mH and refine the exact phase/inductance sweet spot.
- **Change:** replaced woofer.W_LP.L1
- **Hypothesis:** Lowering W_LP.L1 from 1.0mH to 0.78mH reduces woofer phase lag near 1.6 kHz and deepens the reverse-polarity null substantially past S0015 (-18.6 dB @ 1575 Hz) toward -25 to -35 dB around 1600-1650 Hz.
- **Measurements:**
  - `M0029` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 67.7 dB), gated SNR 75.8 dB†
- **Bench notes & impressions:**
  - `N0026` (2026-12-14): Diagnostic L-probe S0016 (W_LP.L1 = 0.6 + 0.18 = 0.78 mH series, ~0.55R bench DCR, tweeter inverted): Pass 1 SNR 59.3 dB / 0.30% THD, Pass 2 SNR 67.7 dB (0.47 dB RMS), gated SNR 75.8 dB. CRITICAL DISCOVERY: dropping W_LP.L1 from 1.00 mH (M0028) to 0.78 mH (M0029) made the null 3.15 dB SHALLOWER at 4.5 ms (-55.72 dB @ 1515 Hz -&gt; -52.57 dB @ 1693 Hz; 6.5 ms: -57.10 -&gt; -54.80 dB, rel sum -21.0 -&gt; -17.8 dB)! This immediately broke the prior tau sign ambiguity and saved us from winding an undersized 0.75-0.80 mH coil: the woofer actually needs SLIGHTLY MORE phase lag than 1.00 mH / 22 uF, not less! 4-point live fit (S0012+S0013+S0015+S0016) now predicts wiring 1.0 + 0.15 = 1.15 mH (or 1.0 + 0.18 = 1.18 mH) as a diagnostic probe will deepen the null to ~-28 dB, and that for the final &lt;= 1.00 mH low-DCR coil the optimal pairing is 1.00 mH (~0.25R) + small parallel cap (+2.2 to +3.3 uF) on top of the soldered 22 uF Audyn.

### Step 16 — `S0017`: Series bench coil probe W_LP.L1 = 1.0mH + 0.15mH (1.15mH) to confirm phase direction (2026-12-14)

- **Parent state:** `S0015`
- **Rationale:** Second diagnostic L-probe on S0015 (tweeter inverted): wire 1.0mH + 0.15mH in series (1.15mH, ~0.65R estimated bench DCR) to confirm that increasing woofer phase lag deepens the null beyond M0028 (1.00mH) and tightly calibrate the (L, +C_Audyn) tradeoff for a smaller, easier-to-wind dual-15AWG final coil.
- **Change:** replaced woofer.W_LP.L1
- **Hypothesis:** Increasing W_LP.L1 from 1.00mH to 1.15mH adds woofer phase lag and deepens the reverse-polarity null past M0028 (-18.6 dB @ 1575 Hz) toward -25 to -30 dB.
- **Measurements:**
  - `M0030` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 67.7 dB), gated SNR 74.2 dB†
- **Bench notes & impressions:**
  - `N0027` (2026-12-14): Diagnostic L-probe S0017 (W_LP.L1 = 1.0 + 0.15 = 1.15 mH series, ~0.65R bench DCR, tweeter inverted): Pass 1 SNR 59.1 dB / 0.26% THD, Pass 2 SNR 67.7 dB (0.51 dB RMS), gated SNR 74.2 dB. CONFIRMED PREDICTION TO WITHIN 0.8 dB: live null plunged to -62.55 dB raw (-26.72 dB rel sum) @ 1504 Hz on 4.5 ms gate, and -65.88 dB raw (-29.58 dB rel sum) @ 1518 Hz on 6.5 ms gate! 5-point live-calibrated phase model (S0012/S0013/S0015/S0016/S0017, all matched within &lt;=0.8 dB) gives the exact (L, +C_Audyn) tradeoff for easier-to-wind coils: avoid going below 0.85 mH (requires +11 to +17 uF, crashing Z_min to 1.8-2.2 Ohm and adding +2.5-3.4 dB W_LP peaking). Best options: (1) Bench 1.00 mH (0.51R) right now + 4.7 uF on Audyn (26.7 uF) -&gt; pred -36 dB null, Z_min 2.98R; (2) Final 1.00 mH single-15AWG (~0.40R, half the wire) or dual-15AWG (~0.25R) + 3.9-4.7 uF on Audyn -&gt; -39 to -51 dB null, Z_min 2.78-2.88R; (3) Compact 0.90 mH + 6.8 uF on Audyn (28.8 uF) -&gt; -32 to -36 dB null, Z_min 2.58-2.71R; (4) Compact 0.85 mH + 8.2 uF on Audyn (30.2 uF) -&gt; -36 to -40 dB null, Z_min 2.47-2.59R.

### Step 17 — `S0018`: Add 6.2uF parallel cap onto 22uF Audyn (W_LP.C1 = 28.2uF) on 1.0mH bench coil (2026-12-14)

- **Parent state:** `S0015`
- **Rationale:** Lock W_LP.C1 = 28.2uF (soldered 22uF Audyn + 6.2uF parallel) on S0015 (T_R1=2.0R, T_R2=4.0R, T_R_SHUNT=15R, W_LP.L1=1.0mH/0.51R bench coil) so we can find the exact compact hand-wound L &lt; 1.0mH for a deep null with tweeter inverted.
- **Change:** woofer.W_LP.C1 22uF -&gt; 28.2uF
- **Hypothesis:** Increasing W_LP.C1 from 22uF to 28.2uF on 1.0mH adds extra woofer phase lag (slightly past optimum at 1.0mH, predicting ~-25 to -32 dB null @ ~1450-1500 Hz) so a smaller ~0.88-0.93 mH low-DCR hand-wound coil will hit the exact -35+ dB null minimum.
- **Measurements:**
  - `M0031` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.6 dB), gated SNR 76.3 dB†, null -39.6 dB @ 1525 Hz†
  - `M0034` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.7 dB), gated SNR 72.6 dB†
- **Verdict (`C0013` vs `S0013`):** `NoSignificantChange` (Low) — M0025 (S0013) -&gt; M0034 (S0018) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Low; 0 significant delta(s), 0 anomaly(ies).
- **Verdict (`C0014` vs `S0015`):** `NoSignificantChange` (Low) — M0027 (S0015) -&gt; M0034 (S0018) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Low; 0 significant delta(s), 0 anomaly(ies).
- **Bench notes & impressions:**
  - `N0028` (2026-12-14): MASSIVE BREAKTHROUGH on S0018 (W_LP.C1 = 22 + 6.2 = 28.2 uF locked, W_LP.L1 = 1.00 mH / 0.51R bench coil, tweeter 2.0R / 10.1uF Alumen / 0.27mH / 4.0R / 15R, tweeter inverted): Pass 1 SNR 59.6 dB / 0.29% THD, Pass 2 SNR 68.6 dB, gated SNR 76.3 dB. RAZOR-SHARP LIVE REVERSE-POLARITY NULL: -66.39 dB raw (-30.57 dB rel sum) @ 1526 Hz on 4.5 ms gate (digest feature -34.2 dB, Q=40.0), and -77.15 dB raw (-40.89 dB rel sum!) @ 1513 Hz on 6.5 ms un-broadened gate (&lt;0.6 deg phase error!). 6-point live-calibrated model (S0012/S0013/S0015/S0016/S0017/S0018) nails M0031 (-39.9 dB fit vs -40.9 dB measured) and predicts with 28.2 uF locked: (1) Next bench diagnostic probe 0.45 + 0.40 = 0.85 mH -&gt; ~-21.3 dB @ 1506 Hz (or 0.60 + 0.18 + 0.15 = 0.93 mH -&gt; ~-26.8 dB) to verify the lower-L slope; (2) Final custom low-DCR (~0.25R) hand-wound coil target = 0.95 mH (pred -38.8 dB @ 1506 Hz, Z_min 2.65R; 0.92 mH -&gt; -31.3 dB; 0.90 mH -&gt; -27.6 dB).
  - `N0031` (2026-12-14): S0018 PROMOTED TO RIGHT-SIDE CHAMPION! Captured clean full two-pass live summed M0034 (normal polarity, W_LP = 1.00mH(0.51R) / 28.2uF \[22uF Audyn + 6.2uF\], W_ZOB = 4.3R + 22uF Jantzen; T_R1 = 2.0R soldered, T_HP = 10.1uF Alumen / 0.27mH(0.25R), T_R2 = 4.0R, T_R_SHUNT = 15R; UMIK-1 0 deg cal 7211809.txt at P1): Pass 1 SNR 59.4 dB / 0.26% THD, Pass 2 XO detail SNR 68.7 dB (0.64 dB RMS), gated SNR 72.6 dB. OFFICIAL xo null (M0031 vs M0034) = -39.6 dB @ 1525.0 Hz (shape=deep_narrow, equiv phase error = 1.2 deg, meets_target=TRUE — nearly 20 dB deeper than target and 17.8 dB deeper than prior champion S0013!). Bandwidth extended to f6_high = 18,780 Hz; B2 dev_rms = 1.61 dB, B3 = -0.95 dB, B4 = -1.62 dB; 6.26-8 kHz CSD decay cleaner than S0013 (-3.4 to -7.0 dB @ 1.5 ms, -2.3 to -3.8 dB @ 2.0 ms). Ready for custom hand-wound low-DCR woofer coil (~0.95-0.98 mH) next.
  - `N0032` (2026-12-14): Published S0018 Champion results and infographics on diyAudio Tang Band coaxial thread: https://www.diyaudio.com/community/threads/tb-new-line-of-coax-drivers.324159/post-8441076

### Step 18 — `S0019`: Series bench coil probe W_LP.L1 = 0.45mH + 0.40mH (0.85mH) with 28.2uF locked (2026-12-14)

- **Parent state:** `S0018`
- **Rationale:** Diagnostic low-L flank probe on S0018 (keeping W_LP.C1 = 28.2uF locked, tweeter inverted): wire 0.45mH + 0.40mH in series (0.85mH, ~0.55R estimated bench DCR) to verify the lower-inductance slope below S0018's -40.9 dB @ 1.00 mH bullseye before winding the final custom low-DCR coil.
- **Change:** replaced woofer.W_LP.L1
- **Hypothesis:** Dropping W_LP.L1 from 1.00mH to 0.85mH with 28.2uF locked moves onto the low-L flank of the -40.9 dB notch, predicting ~-21 to -24 dB null around ~1500-1650 Hz.
- **Measurements:**
  - `M0032` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 67.8 dB), gated SNR 77.0 dB†
- **Bench notes & impressions:**
  - `N0029` (2026-12-14): Diagnostic low-L flank probe S0019 (W_LP.L1 = 0.45 + 0.40 = 0.85 mH series, ~0.55R bench DCR, W_LP.C1 = 28.2 uF locked, tweeter inverted): Pass 1 SNR 59.4 dB / 0.29% THD, Pass 2 SNR 67.8 dB (0.68 dB RMS), gated SNR 77.0 dB. Confirmed smooth, wide valley: live null = -60.70 dB raw (-24.86 dB rel sum) @ 1563 Hz on 4.5 ms gate (digest feature -24.7 dB, Q=20.4), and -62.30 dB raw (-26.51 dB rel sum) @ 1623 Hz on 6.5 ms gate! Even 0.85 mH already beats the -20 dB target by +5 to +6.5 dB, confirming the entire 0.85-1.00 mH window with 28.2 uF locked sits in a deep -25 to -41 dB valley (peaking at -40.9 dB @ 1.00 mH bench DCR, shifting ~0.05 mH lower to ~0.93-0.95 mH at ~0.25R hand-wound DCR). Ready to wind the custom woofer coil starting at ~1.00 mH (or test 1.00+0.13 = 1.13 mH first only if desired to confirm the high-L flank bounces shallower).

### Step 19 — `S0020`: Series bench coil probe W_LP.L1 = 1.00mH + 0.13mH (1.13mH) with 28.2uF locked (2026-12-14)

- **Parent state:** `S0018`
- **Rationale:** Diagnostic high-L flank probe on S0018 (keeping W_LP.C1 = 28.2uF locked, tweeter inverted): wire 1.00mH + 0.13mH in series (1.13mH, ~0.65R estimated bench DCR) to verify the high-inductance side of the -40.9 dB @ 1.00 mH valley before winding the final custom low-DCR coil.
- **Change:** replaced woofer.W_LP.L1
- **Hypothesis:** Increasing W_LP.L1 from 1.00mH to 1.13mH with 28.2uF locked moves past the -40.9 dB minimum onto the high-L flank, making the null shallower (~-24 to -30 dB) and confirming 0.93-1.00 mH as the exact minimum.
- **Measurements:**
  - `M0033` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 68.2 dB), gated SNR 72.9 dB†
- **Bench notes & impressions:**
  - `N0030` (2026-12-14): Diagnostic high-L flank probe S0020 (W_LP.L1 = 1.00 + 0.13 = 1.13 mH series, ~0.65R bench DCR, W_LP.C1 = 28.2 uF locked, tweeter inverted): Pass 1 SNR 59.4 dB / 0.25% THD, Pass 2 SNR 68.2 dB (0.39 dB RMS), gated SNR 72.9 dB. PERFECT SYMMETRIC BRACKET CONFIRMED: live null climbed back shallower on the high-L side to -61.56 dB raw (-25.71 dB rel sum) @ 1482 Hz on 4.5 ms gate (digest feature -30.5 dB, Q=34.5) and -64.64 dB raw (-28.83 dB rel sum) @ 1484 Hz on 6.5 ms gate! Complete 3-point live bracket at 28.2 uF locked: 0.85 mH -&gt; -26.5 dB \| 1.00 mH -&gt; -40.9 dB \[EXACT MINIMUM\] \| 1.13 mH -&gt; -28.8 dB. Ready to wind final low-DCR woofer coil: wind to ~1.00 mH on LC meter, clip in, and unwind a few turns toward ~0.95 mH (at ~0.25-0.35R DCR) to lock the -40+ dB null, then flip tweeter to normal polarity and promote to Champion.

### Step 20 — `S0021`: Add 0.22uF Audyn bypass cap onto W_LP.C1 (22 + 6.2 + 0.22 = 28.42uF) [ACTIVE, CHAMPION] (2026-12-15)

- **Parent state:** `S0018`
- **Rationale:** Added small high-quality 0.22uF Audyn bypass capacitor in parallel across the 28.2uF bulk woofer shunt cap (22uF Audyn + 6.2uF) to help the bulk cap discharge faster. This exact state was installed during the 2026-12-14 RoomFIR 8fS FIR room-correction sweeps.
- **Change:** woofer.W_LP.C1: 28.2uF -&gt; 28.42uF, part none -&gt; Audyn 22uF + 6.2uF + Audyn 0.22uF bypass
- **Hypothesis:** Negligible bulk capacitance shift (+0.78%, 28.2uF -&gt; 28.42uF) preserves S0018 -39.6 dB null alignment while improving high-frequency shunt discharge behavior.
- **Bench notes & impressions:**
  - `N0033` (2026-12-15): S0021 (W_LP.C1 = 22uF Audyn + 6.2uF + 0.22uF Audyn bypass = 28.42uF) measured in-room at listening seat (90 deg vertical UMIK-1, 30 Hz - 20 kHz) for RoomFIR 8fS calibration: Right speaker converged to 0.47 dB RMS (+/-0.4 dB across 400 Hz - 16 kHz), XO excess GD linearized 0.53 ms -&gt; 0.035 ms, pre-EQ L/R midband matched to 0.07 dB.

## Driver Characterization & Bench Notes

### Unfiltered Driver & Probe Measurements

- `M0004` (`DriverNaked`, ways `[woofer]`, pos `P1`) — cal=`7211809.txt`, gated SNR 54.9 dB, f6_hi=4496 Hz
- `M0005` (`DriverNaked`, ways `[woofer]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 62.6 dB, pass1/2 RMS 0.48 dB), gated SNR 64.9 dB, f6_hi=4496 Hz
- `M0006` (`DriverNaked`, ways `[tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 800–12000 Hz (SNR 73.6 dB, pass1/2 RMS 1.57 dB), gated SNR 88.0 dB, f6_hi=19053 Hz

### Bench Notes & Observations

- **`N0002`** (2026-12-12) [`M0005`]: Switched bench rig to calibrated UMIK-1 (0 deg horizontal, cal 7211809.txt) at the same P1 spot driven directly by Gungnir 2 WASAPI Exclusive (no room convolution). Captured naked right woofer in-cabinet: single-pass broadband M0004 (54.9 dB gated SNR), then upgraded capture procedure to automatic two-pass broadband (20-20k Hz, 2s) + detailed crossover-region sweep (750-12k Hz, 4s) for M0005 — raising crossover SNR by +10 dB to 64.9 dB gated (62.6 dB Pass 2, 0.48 dB Pass 1/2 RMS agreement, 0.61% THD). Naked woofer shows smooth B2 passband (+0.14 dB mean, 1.43 dB RMS), natural f6 rolloff at 4496 Hz, cone-edge features at 2.75 kHz (+5.2 dB) &amp; 4.04 kHz (+6.1 dB), and cone breakup at 11.98 kHz (down ~14 dB below passband).
- **`N0003`** (2026-12-12) [`M0006`]: Captured naked right tweeter in-cabinet (normal polarity, UMIK-1 0 deg horizontal cal 7211809.txt at P1, Gungnir 2 direct, D11 &gt;= 800 Hz safety floor) using two-pass capture (Pass 1 800-20k Hz 2s, SNR 62.9 dB, THD 0.031%; Pass 2 800-12k Hz 4s, SNR 73.6 dB, align_shift -0.090 samples; gated SNR 88.0 dB). Key finding: naked tweeter ref level is -28.34 dB vs naked woofer M0005 -35.98 dB (+7.64 dB hotter at 2.83 V), confirming ~7-8 dB padding is needed via a proper impedance-matched L-pad rather than unbalanced series resistance. Usable range 818 Hz - 19.05 kHz; mild coaxial waveguide ripples at 3.52 kHz (-4.2 dB), 5.05 kHz (+5.0 dB), and 11.1/13.0 kHz.

## State Tree

| ID | Side | Parent | Status | Role | Title |
|---|---|---|---|---|---|
| `S0001` | left | `-` | Active | ACTIVE | Rudimentary baseline crossover (left) |
| `S0002` | right | `-` | Active | - | Rudimentary baseline crossover (right) |
| `S0003` | right | `S0002` | Active | - | Add 8R shunt across tweeter (forms 4.3R/8R L-pad after HP) |
| `S0004` | right | `S0003` | Active | - | Add 9.2uF shunt cap on woofer (2nd-order LP 0.6mH / 9.2uF) |
| `S0005` | right | `S0004` | Active | - | Add 4.3R + 22uF Zobel across woofer to damp 2.35 kHz LC peak |
| `S0006` | right | `S0005` | Active | - | Swap tweeter shunt inductor L1 from 0.13mH to 0.18mH (staying 2nd-order) |
| `S0007` | right | `S0006` | Active | - | Swap woofer shunt cap C1 from 9.2uF to 13uF (staying 2nd-order, keeping 10.1uF Alumen) |
| `S0008` | right | `S0007` | Active | - | Increase woofer series L1 from 0.6mH to 1.0mH (2nd-order phase alignment) |
| `S0009` | right | `S0008` | Active | - | Increase woofer shunt cap C1 from 13uF to 16uF (and record 0.51R bench L1 DCR) |
| `S0010` | right | `S0009` | Active | - | Swap tweeter shunt L1 from 0.18mH (0.18R) to 0.27mH (0.25R) |
| `S0011` | right | `S0010` | Active | - | Parallel 2.7uF onto 10.1uF Jantzen Alumen (T_HP.C1 -&gt; 12.8uF) |
| `S0012` | right | `S0010` | Active | - | Keep 10.1uF Alumen solo on S0010 and increase woofer C1 16uF -&gt; 18.2uF |
| `S0013` | right | `S0012` | Active | - | Swap woofer C1 from 18.2uF to single Audyn 22uF base cap |
| `S0014` | right | `S0013` | Active | - | Increase T_R1 1.2R-&gt;2.0R (soldered) and trim T_R2 4.3R-&gt;4.0R to damp 3kHz/6kHz LC ringing |
| `S0015` | right | `S0014` | Active | - | Swap floating tweeter L-pad shunt T_R_SHUNT from 8R to 15R |
| `S0016` | right | `S0015` | Active | - | Series bench coil probe W_LP.L1 = 0.6mH + 0.18mH (0.78mH) to bracket null phase |
| `S0017` | right | `S0015` | Active | - | Series bench coil probe W_LP.L1 = 1.0mH + 0.15mH (1.15mH) to confirm phase direction |
| `S0018` | right | `S0015` | Active | - | Add 6.2uF parallel cap onto 22uF Audyn (W_LP.C1 = 28.2uF) on 1.0mH bench coil |
| `S0019` | right | `S0018` | Active | - | Series bench coil probe W_LP.L1 = 0.45mH + 0.40mH (0.85mH) with 28.2uF locked |
| `S0020` | right | `S0018` | Active | - | Series bench coil probe W_LP.L1 = 1.00mH + 0.13mH (1.13mH) with 28.2uF locked |
| `S0021` | right | `S0018` | Active | ACTIVE, CHAMPION | Add 0.22uF Audyn bypass cap onto W_LP.C1 (22 + 6.2 + 0.22 = 28.42uF) |

## Problems Ledger

| ID | Side | Severity | Kind | Range (Hz) | Status | Title |
|---|---|---|---|---|---|---|
| `P001` | Right | High | Peak | 62–87 | Resolved | Peak +18.8 dB at 73 Hz (Q=9.9) |
| `P002` | Right | High | Peak | 120–169 | Resolved | Peak +18.8 dB at 142 Hz (Q=8.8) |
| `P003` | Right | High | Peak | 175–248 | Resolved | Peak +12.1 dB at 247 Hz (Q=4.7) |
| `P004` | Right | High | Peak | 74–104 | Resolved | Peak +14.5 dB at 88 Hz (Q=11.4) |
| `P005` | Right | High | Peak | 40–56 | Resolved | Peak +14.1 dB at 47 Hz (Q=7.4) |
| `P006` | Right | Low | Dip | 1552–2195 | Regressed | Dip -4.2 dB at 1864 Hz (Q=11.5) |
| `P007` | Right | High | Peak | 261–370 | Resolved | Peak +7.7 dB at 311 Hz (Q=2.1) |
| `P008` | Right | High | Peak | 4160–5883 | Regressed | Peak +5.7 dB at 5047 Hz (Q=8.4) |
| `P009` | Right | High | Dip | 1923–2720 | Resolved | Dip -3.8 dB at 2583 Hz (Q=1.7) |
| `P010` | Right | Low | Dip | 2949–4171 | Regressed | Dip -3.4 dB at 3557 Hz (Q=17.0) |
| `P011` | Right | Medium | Peak | 9109–12881 | Resolved | Peak +2.3 dB at 9395 Hz (Q=14.5) |
| `P012` | Right | High | Peak | 5687–8043 | Regressed | Peak +4.4 dB at 6745 Hz (Q=15.2) |
| `P013` | Right | High | Peak | 347–491 | Resolved | Peak +4.8 dB at 413 Hz (Q=13.0) |
| `P014` | Right | High | Dip | 509–720 | Resolved | Dip -3.6 dB at 510 Hz (Q=4.6) |
| `P015` | Right | Medium | Dip | 1243–1758 | Resolved | Dip -2.4 dB at 1281 Hz (Q=0.5) |
| `P016` | Right | High | Peak | 477–674 | Resolved | Peak +3.5 dB at 567 Hz (Q=21.3) |
| `P017` | Right | High | Peak | 963–1362 | Resolved | Peak +3.8 dB at 1081 Hz (Q=2.4) |
| `P018` | Right | High | Peak | 12245–17317 | Resolved | Peak +12.2 dB at 14074 Hz (Q=40.0) |
| `P019` | Right | Low | Dip | 801–1133 | Resolved | Dip -2.2 dB at 952 Hz (Q=18.5) |
| `P020` | Right | Low | Dip | 6840–9673 | Regressed | Dip -3.8 dB at 8259 Hz (Q=33.9) |
| `P021` | Right | Low | Tilt | 20–200 | Resolved | Band B1 (lf) tilt +9.20 dB/oct (target +0.00) |
| `P022` | Right | High | Shelf | 200–1500 | Resolved | Band B2 (woofer_passband) shelf +2.9 dB vs target |
| `P023` | Right | Low | Tilt | 200–1500 | Resolved | Band B2 (woofer_passband) tilt +0.76 dB/oct (target +0.00) |
| `P024` | Right | Low | Tilt | 1500–6000 | Regressed | Band B3 (xo:X1) tilt +2.15 dB/oct (target +0.00) |
| `P025` | Right | Medium | Shelf | 6000–10000 | Regressed | Band B4 (tweeter_passband) shelf -1.6 dB vs target |
| `P026` | Right | High | Shelf | 10000–20000 | Improving | Band B5 (air) shelf -4.3 dB vs target |
| `P027` | Right | Low | Tilt | 10000–20000 | Improving | Band B5 (air) tilt -4.15 dB/oct (target +0.00) |
| `P028` | Right | Medium | StoredEnergy | 161–213 | Improving | Stored-energy resonance at 180 Hz (+10.3 dB late residual) |
| `P029` | Right | Medium | StoredEnergy | 336–444 | Resolved | Stored-energy resonance at 386 Hz (+11.3 dB late residual) |
| `P030` | Right | Medium | StoredEnergy | 411–543 | Improving | Stored-energy resonance at 480 Hz (+10.8 dB late residual) |
| `P031` | Right | Medium | StoredEnergy | 1231–1628 | Resolved | Stored-energy resonance at 1416 Hz (+8.2 dB late residual) |
| `P032` | Right | Medium | StoredEnergy | 10288–13606 | Resolved | Stored-energy resonance at 10389 Hz (+8.3 dB late residual) |
| `P033` | Right | Medium | StoredEnergy | 7819–10341 | Regressed | Stored-energy resonance at 8246 Hz (+11.1 dB late residual) |
| `P034` | Right | Medium | StoredEnergy | 3690–4881 | Resolved | Stored-energy resonance at 4244 Hz (+7.0 dB late residual) |
| `P035` | Right | Low | Dip | 9339–13207 | Resolved | Dip -2.8 dB at 11544 Hz (Q=24.1) |
| `P036` | Right | Medium | StoredEnergy | 17553–23214 | Improving | Stored-energy resonance at 20186 Hz (+18.0 dB late residual) |
| `P037` | Right | Medium | StoredEnergy | 549–725 | Resolved | Stored-energy resonance at 604 Hz (+9.6 dB late residual) |
| `P038` | Right | Medium | StoredEnergy | 133–176 | Resolved | Stored-energy resonance at 153 Hz (+8.8 dB late residual) |
| `P039` | Right | High | Peak | 2238–3164 | Regressed | Peak +4.8 dB at 2544 Hz (Q=8.4) |
| `P040` | Right | Low | Dip | 394–558 | Resolved | Dip -3.3 dB at 469 Hz (Q=25.9) |
| `P041` | Right | Medium | Peak | 1269–1795 | Resolved | Peak +2.8 dB at 1509 Hz (Q=2.0) |
| `P042` | Right | Medium | Shelf | 1500–6000 | Resolved | Band B3 (xo:X1) shelf -1.6 dB vs target |
| `P043` | Right | Medium | StoredEnergy | 3103–4103 | Regressed | Stored-energy resonance at 3673 Hz (+10.1 dB late residual) |
| `P044` | Right | Medium | StoredEnergy | 14761–19521 | Resolved | Stored-energy resonance at 16975 Hz (+9.8 dB late residual) |
| `P045` | Right | High | Peak | 647–915 | Regressed | Peak +4.0 dB at 850 Hz (Q=2.0) |
| `P046` | Right | Medium | Peak | 1763–2494 | Resolved | Peak +2.7 dB at 2187 Hz (Q=2.4) |
| `P047` | Right | Low | Dip | 3711–5248 | Resolved | Dip -2.0 dB at 4439 Hz (Q=15.0) |
| `P048` | Right | Medium | StoredEnergy | 6575–8695 | Regressed | Stored-energy resonance at 7137 Hz (+11.0 dB late residual) |
| `P049` | Right | High | Peak | 3627–5129 | Regressed | Peak +5.0 dB at 4176 Hz (Q=11.0) |
| `P050` | Right | Medium | Peak | 5750–8132 | Regressed | Peak +2.3 dB at 7742 Hz (Q=20.8) |
| `P051` | Right | Medium | StoredEnergy | 13150–17391 | Resolved | Stored-energy resonance at 15123 Hz (+8.5 dB late residual) |
| `P052` | Right | Medium | StoredEnergy | 4997–6609 | Resolved | Stored-energy resonance at 5747 Hz (+8.3 dB late residual) |
| `P053` | Right | Medium | StoredEnergy | 475–628 | Resolved | Stored-energy resonance at 546 Hz (+7.5 dB late residual) |
| `P054` | Right | Low | Dip | 14004–19805 | Open | Dip -2.6 dB at 16654 Hz (Q=12.9) |
| `P055` | Right | Medium | Peak | 7502–10609 | Open | Peak +2.3 dB at 8921 Hz (Q=10.0) |
| `P056` | Right | Low | Dip | 15721–22232 | Open | Dip -2.0 dB at 18695 Hz (Q=32.8) |
| `P057` | Right | Medium | StoredEnergy | 175–232 | Open | Stored-energy resonance at 202 Hz (+10.0 dB late residual) |

## Comparison & Verdict History

| ID | Type | A -> B | Verdict | Confidence | Summary |
|---|---|---|---|---|---|
| `C0001` | Iteration | `M0001` -> `M0009` | Improved | Low | M0001 (S0002) -&gt; M0009 (S0003) \[Summed, P1\]: verdict=Improved, confidence=Low; 8 significant delta(s), 0 anomaly(ies). |
| `C0002` | Iteration | `M0009` -> `M0010` | Regressed | Low | M0009 (S0003) -&gt; M0010 (S0004) \[Summed, P1\]: verdict=Regressed, confidence=Low; 4 significant delta(s), 1 anomaly(ies). |
| `C0003` | Iteration | `M0011` -> `M0012` | Regressed | Medium | M0011 (S0004) -&gt; M0012 (S0005) \[DriverSolo, P1\]: verdict=Regressed, confidence=Medium; 7 significant delta(s), 0 anomaly(ies). |
| `C0004` | Iteration | `M0010` -> `M0013` | Improved | Medium | M0010 (S0004) -&gt; M0013 (S0005) \[Summed, P1\]: verdict=Improved, confidence=Medium; 4 significant delta(s), 0 anomaly(ies). |
| `C0005` | Iteration | `M0013` -> `M0019` | Regressed | Low | M0013 (S0005) -&gt; M0019 (S0009) \[Summed, P1\]: verdict=Regressed, confidence=Low; 3 significant delta(s), 0 anomaly(ies). |
| `C0006` | Iteration | `M0019` -> `M0020` | Improved | Medium | M0019 (S0009) -&gt; M0020 (S0010) \[Summed, P1\]: verdict=Improved, confidence=Medium; 2 significant delta(s), 0 anomaly(ies). |
| `C0007` | Iteration | `M0013` -> `M0020` | NoSignificantChange | Low | M0013 (S0005) -&gt; M0020 (S0010) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Low; 1 significant delta(s), 0 anomaly(ies). |
| `C0008` | Iteration | `M0020` -> `M0025` | Improved | Medium | M0020 (S0010) -&gt; M0025 (S0013) \[Summed, P1\]: verdict=Improved, confidence=Medium; 2 significant delta(s), 0 anomaly(ies). |
| `C0009` | Iteration | `M0013` -> `M0025` | NoSignificantChange | Low | M0013 (S0005) -&gt; M0025 (S0013) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Low; 0 significant delta(s), 0 anomaly(ies). |
| `C0010` | Iteration | `M0025` -> `M0026` | Regressed | Medium | M0025 (S0013) -&gt; M0026 (S0014) \[Summed, P1\]: verdict=Regressed, confidence=Medium; 6 significant delta(s), 0 anomaly(ies). |
| `C0011` | Iteration | `M0026` -> `M0027` | Improved | Medium | M0026 (S0014) -&gt; M0027 (S0015) \[Summed, P1\]: verdict=Improved, confidence=Medium; 6 significant delta(s), 0 anomaly(ies). |
| `C0012` | Iteration | `M0025` -> `M0027` | NoSignificantChange | Medium | M0025 (S0013) -&gt; M0027 (S0015) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Medium; 0 significant delta(s), 0 anomaly(ies). |
| `C0013` | Iteration | `M0025` -> `M0034` | NoSignificantChange | Low | M0025 (S0013) -&gt; M0034 (S0018) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Low; 0 significant delta(s), 0 anomaly(ies). |
| `C0014` | Iteration | `M0027` -> `M0034` | NoSignificantChange | Low | M0027 (S0015) -&gt; M0034 (S0018) \[Summed, P1\]: verdict=NoSignificantChange, confidence=Low; 0 significant delta(s), 0 anomaly(ies). |

## Chronological Project Journal

| Timestamp (UTC) | Action | Side | Object | Summary |
|---|---|---|---|---|
| `2026-12-12T22:54:38Z` | `project_initialized` | - | `-` | initialized project 'Neon (Tang Band W6-2313 Coaxial)' with S0001 (left) and S0002 (right) |
| `2026-12-12T22:54:39Z` | `session_started` | right | `SE0001` | started session SE0001 (right, pos=P1) |
| `2026-12-12T22:54:39Z` | `measurement_added` | right | `M0001` | imported M0001 (Summed, side=right, ways=\["woofer", "tweeter"\]) from R both |
| `2026-12-12T22:54:39Z` | `measurement_added` | right | `M0002` | imported M0002 (DriverSolo, side=right, ways=\["tweeter"\]) from R tweeter |
| `2026-12-12T22:54:39Z` | `measurement_added` | right | `M0003` | imported M0003 (DriverSolo, side=right, ways=\["woofer"\]) from R woofer |
| `2026-12-12T22:54:40Z` | `digest_computed` | right | `M0001` | computed digest v1 for M0001 |
| `2026-12-12T22:54:40Z` | `problem_updated` | right | `M0001` | problems updated: new=\["P001", "P002", "P003", "P004", "P005", "P006", "P007", "P008", "P009", "P010", "P011", "P012", "P013", "P014", "P015", "P016", "P017", "P018", "P019", "P020", "P021", "P022", "P023", "P024", "P025", "P026", "P027", "P028", "P029", "P030", "P031", "P032", "P033", "P034"\] improved=\["P003", "P008", "P010", "P011", "P008", "P015"\] regressed=\[\] resolved=\[\] |
| `2026-12-12T22:54:40Z` | `digest_computed` | right | `M0002` | computed digest v1 for M0002 |
| `2026-12-12T22:54:40Z` | `digest_computed` | right | `M0003` | computed digest v1 for M0003 |
| `2026-12-12T23:03:31Z` | `session_started` | right | `SE0002` | started session SE0002 (right, pos=P1) |
| `2026-12-12T23:03:37Z` | `measurement_captured` | right | `M0004` | captured M0004 (right, DriverNaked, ways=woofer, pos=P1, timing=None, start=20Hz) |
| `2026-12-12T23:03:37Z` | `digest_computed` | right | `M0004` | computed digest v1 for M0004 |
| `2026-12-12T23:17:05Z` | `measurement_captured` | right | `M0005` | captured M0005 (right, DriverNaked, ways=woofer, pos=P1, timing=None, start=20Hz) |
| `2026-12-12T23:17:05Z` | `repeatability_updated` | right | `M0005` | auto-updated static repeatability at P1 (right) from M0004 vs M0005: sigma=0.19 dB |
| `2026-12-12T23:17:05Z` | `digest_computed` | right | `M0005` | computed digest v1 for M0005 |
| `2026-12-12T23:24:17Z` | `note_added` | right | `N0001` | added note N0001 |
| `2026-12-12T23:24:17Z` | `note_added` | right | `N0002` | added note N0002 |
| `2026-12-12T23:26:16Z` | `measurement_captured` | right | `M0006` | captured M0006 (right, DriverNaked, ways=tweeter, pos=P1, timing=None, start=800Hz) |
| `2026-12-12T23:26:16Z` | `digest_computed` | right | `M0006` | computed digest v1 for M0006 |
| `2026-12-12T23:26:38Z` | `note_added` | right | `N0003` | added note N0003 |
| `2026-12-12T23:33:32Z` | `state_created` | right | `S0003` | S0003 (right) from S0002: added tweeter.T_R_SHUNT |
| `2026-12-12T23:33:53Z` | `measurement_captured` | right | `M0007` | captured M0007 (right, DriverSolo, ways=tweeter, pos=P1, timing=None, start=800Hz) |
| `2026-12-12T23:33:53Z` | `digest_computed` | right | `M0007` | computed digest v1 for M0007 |
| `2026-12-12T23:34:05Z` | `impedance_estimated` | right | `tweeter` | Impedance estimate for right tweeter: Re=4.38 Ohm, fs=885.7 Hz, Qms=1.60, Le=0.02 mH, R2=3.7 Ohm \|\| L2=0.11 mH (fit RMS=0.92 dB from 180 obs across 3 measurement(s)). |
| `2026-12-12T23:34:25Z` | `note_added` | right | `N0004` | added note N0004 |
| `2026-12-12T23:42:29Z` | `measurement_captured` | right | `M0008` | captured M0008 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-12T23:42:29Z` | `digest_computed` | right | `M0008` | computed digest v1 for M0008 |
| `2026-12-12T23:44:07Z` | `note_added` | right | `N0005` | added note N0005 |
| `2026-12-13T03:12:05Z` | `measurement_captured` | right | `M0009` | captured M0009 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T03:12:05Z` | `digest_computed` | right | `M0009` | computed digest v1 for M0009 |
| `2026-12-13T03:12:05Z` | `problem_updated` | right | `M0009` | problems updated: new=\["P035", "P036", "P037", "P038"\] improved=\["P012", "P008", "P006", "P011", "P009", "P014", "P024", "P025", "P027", "P028", "P029"\] regressed=\["P010", "P008", "P012", "P018", "P017"\] resolved=\["P001", "P002", "P003", "P004", "P005", "P007", "P013", "P015", "P016", "P019", "P020", "P021", "P022", "P023", "P026", "P030", "P031", "P032", "P033", "P034"\] |
| `2026-12-13T03:12:20Z` | `problem_updated` | right | `M0009` | problems updated: new=\[\] improved=\["P012", "P008"\] regressed=\["P008", "P012"\] resolved=\[\] |
| `2026-12-13T03:12:20Z` | `comparison_created` | right | `C0001` | C0001: M0001 vs M0009 -&gt; Improved |
| `2026-12-13T03:12:37Z` | `note_added` | right | `N0006` | added note N0006 |
| `2026-12-13T03:24:29Z` | `state_created` | right | `S0004` | S0004 (right) from S0003: set woofer.W_LP.order; replaced woofer.W_LP |
| `2026-12-13T03:24:53Z` | `measurement_captured` | right | `M0010` | captured M0010 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T03:24:53Z` | `digest_computed` | right | `M0010` | computed digest v1 for M0010 |
| `2026-12-13T03:24:53Z` | `problem_updated` | right | `M0010` | problems updated: new=\["P039", "P040", "P041", "P042", "P043", "P044"\] improved=\["P008", "P012", "P011", "P025"\] regressed=\["P008", "P035", "P018", "P012", "P017", "P014", "P023", "P026", "P027", "P036", "P028", "P029", "P030", "P033"\] resolved=\["P006", "P009", "P010", "P024", "P037", "P038"\] |
| `2026-12-13T03:25:11Z` | `problem_updated` | right | `M0010` | problems updated: new=\[\] improved=\["P008", "P012"\] regressed=\["P008", "P012"\] resolved=\[\] |
| `2026-12-13T03:25:11Z` | `comparison_created` | right | `C0002` | C0002: M0009 vs M0010 -&gt; Regressed |
| `2026-12-13T03:25:12Z` | `impedance_estimated` | right | `woofer` | Impedance estimate for right woofer: Re=3.72 Ohm, fs=48.4 Hz, Qms=6.45, Le=0.02 mH, R2=83.2 Ohm \|\| L2=0.71 mH (fit RMS=1.39 dB from 98 obs across 2 measurement(s)). |
| `2026-12-13T03:26:14Z` | `note_added` | right | `N0007` | added note N0007 |
| `2026-12-13T03:31:07Z` | `measurement_captured` | right | `M0011` | captured M0011 (right, DriverSolo, ways=woofer, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T03:31:07Z` | `digest_computed` | right | `M0011` | computed digest v1 for M0011 |
| `2026-12-13T03:31:19Z` | `impedance_estimated` | right | `woofer` | Impedance estimate for right woofer: Re=8.92 Ohm, fs=66.1 Hz, Qms=3.30, Le=0.02 mH, R2=49.0 Ohm \|\| L2=0.97 mH (fit RMS=1.10 dB from 188 obs across 3 measurement(s)). |
| `2026-12-13T03:32:47Z` | `note_added` | right | `N0008` | added note N0008 |
| `2026-12-13T03:45:28Z` | `state_created` | right | `S0005` | S0005 (right) from S0004: added woofer.W_ZOB |
| `2026-12-13T03:45:54Z` | `measurement_captured` | right | `M0012` | captured M0012 (right, DriverSolo, ways=woofer, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T03:45:54Z` | `digest_computed` | right | `M0012` | computed digest v1 for M0012 |
| `2026-12-13T03:46:09Z` | `impedance_estimated` | right | `woofer` | Impedance estimate for right woofer: Re=8.23 Ohm, fs=65.5 Hz, Qms=3.42, Le=0.02 mH, R2=52.0 Ohm \|\| L2=1.05 mH (fit RMS=0.96 dB from 278 obs across 4 measurement(s)). |
| `2026-12-13T03:46:20Z` | `comparison_created` | right | `C0003` | C0003: M0011 vs M0012 -&gt; Regressed |
| `2026-12-13T03:46:57Z` | `note_added` | right | `N0009` | added note N0009 |
| `2026-12-13T03:52:08Z` | `measurement_captured` | right | `M0013` | captured M0013 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T03:52:08Z` | `digest_computed` | right | `M0013` | computed digest v1 for M0013 |
| `2026-12-13T03:52:08Z` | `problem_updated` | right | `M0013` | problems updated: new=\["P045", "P046"\] improved=\["P008", "P012", "P039", "P026", "P036", "P028", "P028", "P029"\] regressed=\["P008", "P017", "P012", "P006", "P023", "P024", "P030", "P044", "P038"\] resolved=\["P025", "P033", "P040", "P041", "P042", "P043"\] |
| `2026-12-13T03:52:23Z` | `problem_updated` | right | `M0013` | problems updated: new=\[\] improved=\["P008", "P012", "P028"\] regressed=\["P008", "P012", "P028"\] resolved=\[\] |
| `2026-12-13T03:52:23Z` | `comparison_created` | right | `C0004` | C0004: M0010 vs M0013 -&gt; Improved |
| `2026-12-13T03:52:40Z` | `note_added` | right | `N0010` | added note N0010 |
| `2026-12-13T03:56:10Z` | `measurement_captured` | right | `M0014` | captured M0014 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T03:56:11Z` | `digest_computed` | right | `M0014` | computed digest v1 for M0014 |
| `2026-12-13T03:56:43Z` | `state_promoted` | right | `S0005` | champion_state\[right\] = S0005 |
| `2026-12-13T03:56:43Z` | `note_added` | right | `N0011` | added note N0011 |
| `2026-12-13T04:06:38Z` | `state_created` | right | `S0006` | S0006 (right) from S0005: tweeter.T_HP.L1 0.13mH -&gt; 0.18mH |
| `2026-12-13T04:07:05Z` | `measurement_captured` | right | `M0015` | captured M0015 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T04:07:05Z` | `digest_computed` | right | `M0015` | computed digest v1 for M0015 |
| `2026-12-13T04:08:06Z` | `note_added` | right | `N0012` | added note N0012 |
| `2026-12-13T04:12:30Z` | `state_created` | right | `S0007` | S0007 (right) from S0006: woofer.W_LP.C1 9.2uF -&gt; 13uF |
| `2026-12-13T04:13:28Z` | `measurement_captured` | right | `M0016` | captured M0016 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T04:13:28Z` | `digest_computed` | right | `M0016` | computed digest v1 for M0016 |
| `2026-12-13T04:20:05Z` | `note_added` | right | `N0013` | added note N0013 |
| `2026-12-13T13:16:31Z` | `state_created` | right | `S0008` | S0008 (right) from S0007: woofer.W_LP.L1 0.6mH -&gt; 1.0mH |
| `2026-12-13T13:16:51Z` | `measurement_captured` | right | `M0017` | captured M0017 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T13:16:51Z` | `digest_computed` | right | `M0017` | computed digest v1 for M0017 |
| `2026-12-13T13:18:50Z` | `note_added` | right | `N0014` | added note N0014 |
| `2026-12-13T13:35:38Z` | `state_created` | right | `S0009` | S0009 (right) from S0008: woofer.W_LP.C1 13uF -&gt; 16uF; replaced woofer.W_LP.L1 |
| `2026-12-13T13:35:58Z` | `measurement_captured` | right | `M0018` | captured M0018 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T13:35:59Z` | `digest_computed` | right | `M0018` | computed digest v1 for M0018 |
| `2026-12-13T13:37:15Z` | `note_added` | right | `N0015` | added note N0015 |
| `2026-12-13T13:42:18Z` | `measurement_captured` | right | `M0019` | captured M0019 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T13:42:18Z` | `digest_computed` | right | `M0019` | computed digest v1 for M0019 |
| `2026-12-13T13:42:18Z` | `problem_updated` | right | `M0019` | problems updated: new=\["P047", "P048"\] improved=\["P008", "P008", "P014", "P020", "P010", "P027"\] regressed=\["P018", "P035", "P006", "P017", "P020", "P039", "P014", "P010", "P046", "P024", "P036", "P028", "P029", "P030", "P032", "P033"\] resolved=\["P011", "P012", "P023", "P038", "P044", "P045"\] |
| `2026-12-13T13:42:33Z` | `problem_updated` | right | `M0019` | problems updated: new=\[\] improved=\["P008", "P014", "P020", "P010"\] regressed=\["P008", "P020", "P014", "P010"\] resolved=\[\] |
| `2026-12-13T13:42:33Z` | `comparison_created` | right | `C0005` | C0005: M0013 vs M0019 -&gt; Regressed |
| `2026-12-13T13:43:30Z` | `note_added` | right | `N0016` | added note N0016 |
| `2026-12-13T13:53:29Z` | `state_created` | right | `S0010` | S0010 (right) from S0009: replaced tweeter.T_HP.L1 |
| `2026-12-13T13:53:49Z` | `measurement_captured` | right | `M0020` | captured M0020 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T13:53:50Z` | `digest_computed` | right | `M0020` | computed digest v1 for M0020 |
| `2026-12-13T13:53:50Z` | `problem_updated` | right | `M0020` | problems updated: new=\[\] improved=\["P017", "P039", "P014", "P008", "P010", "P024", "P036", "P029", "P030"\] regressed=\["P018", "P039", "P010", "P008", "P020", "P045", "P047", "P011", "P023", "P027", "P028"\] resolved=\["P032", "P046", "P048"\] |
| `2026-12-13T13:54:04Z` | `problem_updated` | right | `M0020` | problems updated: new=\[\] improved=\["P039", "P014", "P008", "P010"\] regressed=\["P039", "P010", "P008", "P014"\] resolved=\[\] |
| `2026-12-13T13:54:04Z` | `comparison_created` | right | `C0006` | C0006: M0019 vs M0020 -&gt; Improved |
| `2026-12-13T13:54:04Z` | `problem_updated` | right | `M0020` | problems updated: new=\[\] improved=\["P039", "P014", "P008", "P010"\] regressed=\["P039", "P010", "P008", "P014"\] resolved=\[\] |
| `2026-12-13T13:54:04Z` | `comparison_created` | right | `C0007` | C0007: M0013 vs M0020 -&gt; NoSignificantChange |
| `2026-12-13T13:54:34Z` | `note_added` | right | `N0017` | added note N0017 |
| `2026-12-13T13:58:23Z` | `measurement_captured` | right | `M0021` | captured M0021 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T13:58:23Z` | `digest_computed` | right | `M0021` | computed digest v1 for M0021 |
| `2026-12-13T13:59:22Z` | `note_added` | right | `N0018` | added note N0018 |
| `2026-12-13T14:08:42Z` | `state_created` | right | `S0011` | S0011 (right) from S0010: tweeter.T_HP.C1 10.1uF -&gt; 12.8uF |
| `2026-12-13T14:09:04Z` | `measurement_captured` | right | `M0022` | captured M0022 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T14:09:04Z` | `digest_computed` | right | `M0022` | computed digest v1 for M0022 |
| `2026-12-13T14:10:09Z` | `note_added` | right | `N0019` | added note N0019 |
| `2026-12-13T14:19:27Z` | `state_created` | right | `S0012` | S0012 (right) from S0010: woofer.W_LP.C1 16uF -&gt; 18.2uF |
| `2026-12-13T14:19:48Z` | `measurement_captured` | right | `M0023` | captured M0023 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T14:19:48Z` | `digest_computed` | right | `M0023` | computed digest v1 for M0023 |
| `2026-12-13T14:21:23Z` | `note_added` | right | `N0020` | added note N0020 |
| `2026-12-13T14:30:22Z` | `state_created` | right | `S0013` | S0013 (right) from S0012: woofer.W_LP.C1 18.2uF -&gt; 22uF |
| `2026-12-13T14:30:44Z` | `measurement_captured` | right | `M0024` | captured M0024 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T14:30:44Z` | `digest_computed` | right | `M0024` | computed digest v1 for M0024 |
| `2026-12-13T14:31:36Z` | `note_added` | right | `N0021` | added note N0021 |
| `2026-12-13T14:43:01Z` | `measurement_captured` | right | `M0025` | captured M0025 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-13T14:43:01Z` | `digest_computed` | right | `M0025` | computed digest v1 for M0025 |
| `2026-12-13T14:43:01Z` | `problem_updated` | right | `M0025` | problems updated: new=\[\] improved=\["P035", "P014", "P026", "P028"\] regressed=\["P018", "P006", "P010", "P008", "P039", "P014", "P020", "P045", "P024", "P036", "P029", "P030", "P037", "P038"\] resolved=\["P011", "P023", "P033"\] |
| `2026-12-13T14:43:13Z` | `problem_updated` | right | `M0025` | problems updated: new=\[\] improved=\["P014"\] regressed=\["P014"\] resolved=\[\] |
| `2026-12-13T14:43:13Z` | `comparison_created` | right | `C0008` | C0008: M0020 vs M0025 -&gt; Improved |
| `2026-12-13T14:43:13Z` | `problem_updated` | right | `M0025` | problems updated: new=\[\] improved=\["P014"\] regressed=\["P014"\] resolved=\[\] |
| `2026-12-13T14:43:13Z` | `comparison_created` | right | `C0009` | C0009: M0013 vs M0025 -&gt; NoSignificantChange |
| `2026-12-13T14:43:39Z` | `state_promoted` | right | `S0013` | champion_state\[right\] = S0013 |
| `2026-12-13T14:46:29Z` | `note_added` | right | `N0022` | added note N0022 |
| `2026-12-14T01:21:30Z` | `state_created` | right | `S0014` | S0014 (right) from S0013: tweeter.T_R1.R 1.2R -&gt; 2.0R; tweeter.T_R2.R 4.3R -&gt; 4.0R |
| `2026-12-14T01:21:51Z` | `measurement_captured` | right | `M0026` | captured M0026 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T01:21:51Z` | `digest_computed` | right | `M0026` | computed digest v1 for M0026 |
| `2026-12-14T01:21:51Z` | `problem_updated` | right | `M0026` | problems updated: new=\["P049", "P050", "P051"\] improved=\["P017", "P006", "P010", "P035", "P039", "P020", "P024", "P027", "P029", "P028", "P030"\] regressed=\["P012", "P011", "P042", "P025", "P026", "P044", "P033"\] resolved=\["P014", "P018", "P037", "P038", "P045", "P047"\] |
| `2026-12-14T01:22:15Z` | `digest_computed` | right | `M0025` | computed digest v1 for M0025 |
| `2026-12-14T01:22:15Z` | `comparison_created` | right | `C0010` | C0010: M0025 vs M0026 -&gt; Regressed |
| `2026-12-14T01:25:38Z` | `note_added` | right | `N0023` | added note N0023 |
| `2026-12-14T01:35:02Z` | `state_created` | right | `S0015` | S0015 (right) from S0014: tweeter.T_R_SHUNT.R 8R -&gt; 15R |
| `2026-12-14T01:37:35Z` | `measurement_captured` | right | `M0027` | captured M0027 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T01:37:35Z` | `digest_computed` | right | `M0027` | computed digest v1 for M0027 |
| `2026-12-14T01:37:35Z` | `problem_updated` | right | `M0027` | problems updated: new=\["P052", "P053"\] improved=\["P006", "P010", "P026", "P029", "P033"\] regressed=\["P008", "P039", "P049", "P050", "P024", "P036", "P028", "P030", "P031"\] resolved=\["P025", "P042", "P044", "P051"\] |
| `2026-12-14T01:37:46Z` | `comparison_created` | right | `C0011` | C0011: M0026 vs M0027 -&gt; Improved |
| `2026-12-14T01:37:46Z` | `comparison_created` | right | `C0012` | C0012: M0025 vs M0027 -&gt; NoSignificantChange |
| `2026-12-14T01:38:47Z` | `note_added` | right | `N0024` | added note N0024 |
| `2026-12-14T01:48:29Z` | `measurement_captured` | right | `M0028` | captured M0028 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T01:48:29Z` | `digest_computed` | right | `M0028` | computed digest v1 for M0028 |
| `2026-12-14T01:49:36Z` | `note_added` | right | `N0025` | added note N0025 |
| `2026-12-14T01:58:42Z` | `state_created` | right | `S0016` | S0016 (right) from S0015: replaced woofer.W_LP.L1 |
| `2026-12-14T01:59:06Z` | `measurement_captured` | right | `M0029` | captured M0029 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T01:59:07Z` | `digest_computed` | right | `M0029` | computed digest v1 for M0029 |
| `2026-12-14T02:00:17Z` | `note_added` | right | `N0026` | added note N0026 |
| `2026-12-14T02:07:54Z` | `state_created` | right | `S0017` | S0017 (right) from S0015: replaced woofer.W_LP.L1 |
| `2026-12-14T02:08:21Z` | `measurement_captured` | right | `M0030` | captured M0030 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T02:08:21Z` | `digest_computed` | right | `M0030` | computed digest v1 for M0030 |
| `2026-12-14T02:09:40Z` | `note_added` | right | `N0027` | added note N0027 |
| `2026-12-14T03:50:01Z` | `state_created` | right | `S0018` | S0018 (right) from S0015: woofer.W_LP.C1 22uF -&gt; 28.2uF |
| `2026-12-14T03:50:24Z` | `measurement_captured` | right | `M0031` | captured M0031 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T03:50:24Z` | `digest_computed` | right | `M0031` | computed digest v1 for M0031 |
| `2026-12-14T03:51:21Z` | `note_added` | right | `N0028` | added note N0028 |
| `2026-12-14T03:55:41Z` | `state_created` | right | `S0019` | S0019 (right) from S0018: replaced woofer.W_LP.L1 |
| `2026-12-14T03:56:03Z` | `measurement_captured` | right | `M0032` | captured M0032 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T03:56:03Z` | `digest_computed` | right | `M0032` | computed digest v1 for M0032 |
| `2026-12-14T03:56:33Z` | `note_added` | right | `N0029` | added note N0029 |
| `2026-12-14T04:02:38Z` | `state_created` | right | `S0020` | S0020 (right) from S0018: replaced woofer.W_LP.L1 |
| `2026-12-14T04:03:01Z` | `measurement_captured` | right | `M0033` | captured M0033 (right, NullReverse, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T04:03:01Z` | `digest_computed` | right | `M0033` | computed digest v1 for M0033 |
| `2026-12-14T04:03:30Z` | `note_added` | right | `N0030` | added note N0030 |
| `2026-12-14T04:11:04Z` | `active_state_changed` | right | `S0018` | active_state\[right\] = S0018 |
| `2026-12-14T04:11:49Z` | `measurement_captured` | right | `M0034` | captured M0034 (right, Summed, ways=woofer+tweeter, pos=P1, timing=None, start=20Hz) |
| `2026-12-14T04:11:49Z` | `digest_computed` | right | `M0034` | computed digest v1 for M0034 |
| `2026-12-14T04:11:49Z` | `problem_updated` | right | `M0034` | problems updated: new=\["P054", "P055", "P056", "P057"\] improved=\["P036", "P030", "P028"\] regressed=\["P008", "P049", "P039", "P012", "P006", "P045", "P020", "P010", "P025", "P033", "P048", "P043"\] resolved=\["P011", "P017", "P029", "P031", "P035", "P052", "P053"\] |
| `2026-12-14T04:12:01Z` | `comparison_created` | right | `C0013` | C0013: M0025 vs M0034 -&gt; NoSignificantChange |
| `2026-12-14T04:12:02Z` | `comparison_created` | right | `C0014` | C0014: M0027 vs M0034 -&gt; NoSignificantChange |
| `2026-12-14T04:12:16Z` | `state_promoted` | right | `S0018` | champion_state\[right\] = S0018 |
| `2026-12-14T04:13:02Z` | `note_added` | right | `N0031` | added note N0031 |
| `2026-12-14T04:42:56Z` | `note_added` | right | `N0032` | added note N0032 |
| `2026-12-15T00:58:47Z` | `state_created` | right | `S0021` | S0021 (right) from S0018: woofer.W_LP.C1: 28.2uF -&gt; 28.42uF, part none -&gt; Audyn 22uF + 6.2uF + Audyn 0.22uF bypass |
| `2026-12-15T00:59:02Z` | `state_promoted` | right | `S0021` | champion_state\[right\] = S0021 |
| `2026-12-15T00:59:03Z` | `note_added` | right | `N0033` | added note N0033 |

