# Crossover Development Report — Neon (Tang Band W6-2313 Coaxial)

External passive 2-way crossover design for the Tang Band W6-2313 6.5-inch coaxial driver. Baseline starts from a rudimentary crossover measured in neon.mdat (right speaker, P1 at 21 in / 15 deg inward).

**Summary:** Project 'Neon (Tang Band W6-2313 Coaxial)' (3 states, 8 measurements, 0 stale digests); active L=Some("S0001") R=Some("S0003"); champion L=None R=None.

- **Project slug:** `neon`
- **Focus side / state:** `right` / `S0003` (Add 8R shunt across tweeter (forms 4.3R/8R L-pad after HP))
- **States:** 3 | **Measurements:** 8 | **Stale digests:** 0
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

![Naked Driver Responses (Unfiltered)](charts/neon_naked_drivers.svg)

### Simulated Electrical Transfer

![Simulated Electrical Transfer](charts/neon_electrical_transfer.svg)

### Simulated Input Impedance & EPDR

![Simulated Input Impedance & EPDR](charts/neon_impedance.svg)

## Step-by-Step Build & Design Log (`right` side)

### Step 1 — `S0002`: Rudimentary baseline crossover (right) (2026-12-12)

- **Rationale:** Initial bench crossover on Tang Band W6-2313 measured in neon.mdat: 1st-order 0.6 mH woofer LP; 1.2R + 2nd-order 10.1uF/0.13mH tweeter HP + 4.3R series, normal polarity.
- **Measurements:**
  - `M0001` (`Summed`, ways `[woofer, tweeter]`, pos `P1`) — cal=`embedded`, gated SNR 102.0 dB, XO 2340 Hz, slopes -10.0/17.9 dB/oct, phase Some(-135.2)°
  - `M0002` (`DriverSolo`, ways `[tweeter]`, pos `P1`) — cal=`embedded`, gated SNR 102.6 dB, XO 2340 Hz, slopes -10.0/17.9 dB/oct, phase Some(-135.2)°
  - `M0003` (`DriverSolo`, ways `[woofer]`, pos `P1`) — cal=`embedded`, gated SNR 85.7 dB, XO 2340 Hz, slopes -10.0/17.9 dB/oct, phase Some(-135.2)°
- **Bench notes & impressions:**
  - `N0001` (2026-12-12): Baseline bench measurement imported from neon.mdat (Dayton iMM-6 at P1: 21 in, 15 deg inward, normal polarity on both drivers). Rudimentary crossover (woofer 0.6 mH 1st-order LP; tweeter 1.2R -&gt; 10.1uF/0.13mH 2nd-order HP -&gt; 4.3R) crosses acoustically at 2340 Hz with asymmetric slopes (-10.0 / +17.9 dB/oct), 7.0 mm coaxial offset, -135 deg phase cancellation dip (-6.5 to -9.1 dB across 1.8-2.3 kHz), +7.9 dB hot tweeter shelf in B4, underdamped HP peak near 4.3-5.0 kHz, and low simulated Z_min = 2.63 Ohm @ 4305 Hz (EPDR 1.46 Ohm).

### Step 2 — `S0003`: Add 8R shunt across tweeter (forms 4.3R/8R L-pad after HP) [ACTIVE] (2026-12-12)

- **Parent state:** `S0002`
- **Rationale:** Convert post-HP 4.3R series resistor into a 4.3R/8R L-pad across the tweeter to tame the +7.6 dB tweeter sensitivity surplus and damp the underdamped 10.1uF/0.13mH HP filter.
- **Change:** added tweeter.T_R_SHUNT
- **Hypothesis:** Adding 8R shunt across the tweeter reduces tweeter passband level by ~2.4 dB (B4/B5), damps the underdamped HP hump near 4-5 kHz, and raises Z_min from 2.63 to 2.82 Ohm.
- **Expected:** level_mean_db Down @ 6000–10000 Hz (-2.4 dB)
- **Measurements:**
  - `M0007` (`DriverSolo`, ways `[tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 800–12000 Hz (SNR 68.2 dB), gated SNR 81.5 dB
  - `M0008` (`NullReverse`, ways `[woofer, tweeter]`, pos `P1`) — cal=`7211809.txt`, 2-pass XO 750–12000 Hz (SNR 69.6 dB), gated SNR 76.5 dB
- **Bench notes & impressions:**
  - `N0004` (2026-12-12): Captured right tweeter solo M0007 on S0003 (1.2R -&gt; 10.1uF/0.13mH HP -&gt; 4.3R series + 8R shunt L-pad, normal polarity, UMIK-1 0 deg cal 7211809.txt at P1, D11 &gt;= 800 Hz floor). Two-pass capture: Pass 1 62.1 dB SNR / 0.035% THD, Pass 2 68.2 dB SNR (align +0.022 samples, 1.08 dB RMS agreement), gated SNR 81.5 dB. Ref level dropped from -28.34 dB (naked M0006) to -34.13 dB (-5.79 dB, now within 1.85 dB of naked woofer M0005 -35.98 dB); acoustic f6_low = 2487 Hz. Acoustic-ratio impedance fit (M0006+M0007, 0.92 dB RMS) revealed the W6-2313 tweeter actually presents ~6.5-8.2 Ohm across 3-19 kHz (Re ~ 4.4 Ohm, fs ~ 886 Hz), explaining both the -5.79 dB attenuation (vs -7.28 dB into 3.6 Ohm) and the remaining underdamped HP hump near 4.26-5.08 kHz (filter sees ~7.9 Ohm vs Z0 = sqrt(0.13mH/10.1uF) = 3.59 Ohm).
  - `N0005` (2026-12-12): Captured M0008 on S0003 with both drivers connected and tweeter inverted (Pass 1 61.0 dB SNR / 0.17% THD, Pass 2 69.6 dB SNR, gated SNR 76.5 dB, UMIK-1 0 deg cal 7211809.txt). Confirmed prediction: with S0003's 1st-order LP / 2nd-order HP, inverted tweeter sums constructively across 2.0-2.6 kHz (-32.6 dB @ 2560 Hz, filling the baseline -9 dB hole) with tweeter shelf now matching woofer passband (-34 to -36 dB across 7.8-12 kHz), leaving only the underdamped 4.3-5.0 kHz HP hump. What-if optimization against M0005/M0006 + fitted tweeter Z(f) found that upgrading to 2nd-order woofer LP (0.6mH / 10uF) + 3rd-order tweeter HP (4.7uF / 0.47mH / 10.1uF) + L-pad (removing 1.2R pre-filter resistor), NORMAL polarity, aligns acoustic phase at ~1.9 kHz for a -30.2 dB null (with existing 4.3R/8R L-pad) or -35.3 dB null @ 1908 Hz (with 4.7R/6.8R L-pad) while raising Z_min from 2.63 to 3.41 Ohm.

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
| `S0003` | right | `S0002` | Active | ACTIVE | Add 8R shunt across tweeter (forms 4.3R/8R L-pad after HP) |

## Current Circuit Description (`S0003`)

Tweeter (normal): 1.2R series resistor -&gt; 2nd-order high-pass \[10.1uF series -&gt; 0.13mH shunt\] -&gt; 4.3R series resistor -&gt; 8R shunt resistor. Nominal T_HP electrical -3 dB ~= 3.45 kHz into 3.6R Re (approximation; X10 simulation uses impedance model).
Woofer (normal): 1st-order low-pass \[0.6mH series\]. Nominal W_LP electrical -3 dB ~= 955 Hz into 3.6R Re (approximation; X10 simulation uses impedance model).

### ASCII Ladders

**Way `tweeter`:**
```text
AMP+--[1.2R]--[10.1uF]--T1--[4.3R]--T2-- TWEETER(+)
  T1 (T_HP -> GND): 0.13mH
  T2 (T_R_SHUNT -> GND): 8R
```

**Way `woofer`:**
```text
AMP+--[0.6mH]-- WOOFER(+)
```

## Problems Ledger

| ID | Side | Severity | Kind | Range (Hz) | Status | Title |
|---|---|---|---|---|---|---|
| `P001` | Right | High | Peak | 62–87 | Open | Peak +18.8 dB at 73 Hz (Q=9.9) |
| `P002` | Right | High | Peak | 120–169 | Open | Peak +18.8 dB at 142 Hz (Q=8.8) |
| `P003` | Right | High | Peak | 175–248 | Improving | Peak +12.1 dB at 247 Hz (Q=4.7) |
| `P004` | Right | High | Peak | 74–104 | Open | Peak +14.5 dB at 88 Hz (Q=11.4) |
| `P005` | Right | High | Peak | 40–56 | Open | Peak +14.1 dB at 47 Hz (Q=7.4) |
| `P006` | Right | High | Dip | 1552–2195 | Open | Dip -9.1 dB at 1846 Hz (Q=8.4) |
| `P007` | Right | High | Peak | 261–370 | Open | Peak +7.7 dB at 311 Hz (Q=2.1) |
| `P008` | Right | High | Peak | 4160–5883 | Improving | Peak +4.3 dB at 4325 Hz (Q=1.2) |
| `P009` | Right | High | Dip | 1923–2720 | Open | Dip -6.5 dB at 2287 Hz (Q=1.8) |
| `P010` | Right | High | Dip | 2949–4171 | Improving | Dip -5.5 dB at 3090 Hz (Q=1.5) |
| `P011` | Right | High | Peak | 9109–12881 | Improving | Peak +4.6 dB at 9445 Hz (Q=4.5) |
| `P012` | Right | High | Peak | 5687–8043 | Open | Peak +4.9 dB at 6763 Hz (Q=6.0) |
| `P013` | Right | High | Peak | 347–491 | Open | Peak +4.8 dB at 413 Hz (Q=13.0) |
| `P014` | Right | Low | Dip | 509–720 | Open | Dip -4.8 dB at 605 Hz (Q=34.0) |
| `P015` | Right | Medium | Dip | 1243–1758 | Improving | Dip -2.4 dB at 1281 Hz (Q=0.5) |
| `P016` | Right | High | Peak | 477–674 | Open | Peak +3.5 dB at 567 Hz (Q=21.3) |
| `P017` | Right | Medium | Peak | 963–1362 | Open | Peak +2.7 dB at 1145 Hz (Q=14.5) |
| `P018` | Right | Medium | Peak | 12245–17317 | Open | Peak +2.7 dB at 14562 Hz (Q=40.0) |
| `P019` | Right | Low | Dip | 801–1133 | Open | Dip -2.2 dB at 952 Hz (Q=18.5) |
| `P020` | Right | Low | Dip | 6840–9673 | Open | Dip -1.9 dB at 8134 Hz (Q=37.2) |
| `P021` | Right | Low | Tilt | 20–200 | Open | Band B1 (lf) tilt +9.20 dB/oct (target +0.00) |
| `P022` | Right | High | Shelf | 200–1500 | Open | Band B2 (woofer_passband) shelf +2.9 dB vs target |
| `P023` | Right | Low | Tilt | 200–1500 | Open | Band B2 (woofer_passband) tilt -3.04 dB/oct (target +0.00) |
| `P024` | Right | Low | Tilt | 1500–6000 | Open | Band B3 (xo:X1) tilt +8.33 dB/oct (target +0.00) |
| `P025` | Right | High | Shelf | 6000–10000 | Open | Band B4 (tweeter_passband) shelf +7.9 dB vs target |
| `P026` | Right | High | Shelf | 10000–20000 | Open | Band B5 (air) shelf +3.7 dB vs target |
| `P027` | Right | Low | Tilt | 10000–20000 | Open | Band B5 (air) tilt -7.65 dB/oct (target +0.00) |
| `P028` | Right | Medium | StoredEnergy | 161–213 | Open | Stored-energy resonance at 185 Hz (+15.5 dB late residual) |
| `P029` | Right | Medium | StoredEnergy | 336–444 | Open | Stored-energy resonance at 386 Hz (+12.4 dB late residual) |
| `P030` | Right | Medium | StoredEnergy | 411–543 | Open | Stored-energy resonance at 473 Hz (+10.8 dB late residual) |
| `P031` | Right | Medium | StoredEnergy | 1231–1628 | Open | Stored-energy resonance at 1416 Hz (+7.8 dB late residual) |
| `P032` | Right | Medium | StoredEnergy | 10288–13606 | Open | Stored-energy resonance at 11831 Hz (+7.2 dB late residual) |
| `P033` | Right | Medium | StoredEnergy | 7819–10341 | Open | Stored-energy resonance at 8992 Hz (+7.0 dB late residual) |
| `P034` | Right | Medium | StoredEnergy | 3690–4881 | Open | Stored-energy resonance at 4244 Hz (+7.0 dB late residual) |

## Comparison & Verdict History

_No comparisons recorded yet._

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

