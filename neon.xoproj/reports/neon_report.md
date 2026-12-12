# Crossover Development Report — Neon (Tang Band W6-2313 Coaxial)

**Summary:** Project 'Neon (Tang Band W6-2313 Coaxial)' (2 states, 3 measurements, 0 stale digests); active L=Some("S0001") R=Some("S0002"); champion L=None R=None.

- **Project slug:** `neon`
- **Focus side / state:** `right` / `S0002` (Rudimentary baseline crossover (right))
- **States:** 2 | **Measurements:** 3 | **Stale digests:** 0

## Acoustic & Electrical Curves

### Summed & Reverse-Null Response

![Summed & Reverse-Null Response](charts/neon_summed_and_null.svg)

### Simulated Electrical Transfer

![Simulated Electrical Transfer](charts/neon_electrical_transfer.svg)

## State Tree

| ID | Side | Parent | Status | Role | Title |
|---|---|---|---|---|---|
| `S0001` | left | `-` | Active | ACTIVE | Rudimentary baseline crossover (left) |
| `S0002` | right | `-` | Active | ACTIVE | Rudimentary baseline crossover (right) |

## Current Circuit Description (`S0002`)

Tweeter (normal): 1.2R series resistor -&gt; 2nd-order high-pass \[10.1uF series -&gt; 0.13mH shunt\] -&gt; 4.3R series resistor. Nominal T_HP electrical -3 dB ~= 3.45 kHz into 3.6R Re (approximation; X10 simulation uses impedance model).
Woofer (normal): 1st-order low-pass \[0.6mH series\]. Nominal W_LP electrical -3 dB ~= 955 Hz into 3.6R Re (approximation; X10 simulation uses impedance model).

### ASCII Ladders

**Way `tweeter`:**
```text
AMP+--[1.2R]--[10.1uF]--T1--[4.3R]-- TWEETER(+)
  T1 (T_HP -> GND): 0.13mH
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

