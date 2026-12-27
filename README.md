# Industrial Pressure Sensor & Transmitter Engineering Reference

Practical field formulas, 5-point calibration tables, PLC loop resistance math, and process thread references for industrial automation engineers, OEM machine builders, and instrumentation technicians.

Maintained by the engineering team at **[YUFAVOR](https://global.yufavor.com/)** (Shanghai Yufavor Sensor Instrument Co., Ltd.).

---

## Interactive Online Engineering Calculators (Free, No Login)

- **[4–20 mA Loop Scaling & Max Load Resistance Calculator](https://global.yufavor.com/en/tools/4-20ma-calculator)** — Generate 5-point calibration tables (0%, 25%, 50%, 75%, 100%) and verify 24 VDC 2-wire loop resistance margins.
- **[Voltage Output Calculator (0.5–4.5 V / 0–5 V / 0–10 V)](https://global.yufavor.com/en/tools/voltage-output-calculator)** — Convert ratiometric 5 VDC sensor outputs, 10-bit / 12-bit MCU ADC counts, and live-zero fault bands.
- **[Industrial Pressure Unit Converter](https://global.yufavor.com/en/tools/pressure-unit-converter)** — Convert instantly across `bar`, `MPa`, `kPa`, `PSI`, `Pa`, and `mH₂O` (hydrostatic water column).

---

## 1. Two-Wire 4–20 mA Scaling & Loop Resistance Math

### Linear Engineering Scaling
For a transmitter calibrated from $P_{\min}$ (at 4 mA) to $P_{\max}$ (at 20 mA):

```text
P = P_min + ((I_mA - 4) / 16) * (P_max - P_min)
I_mA = 4 + ((P - P_min) / (P_max - P_min)) * 16
```

### 5-Point Field Calibration Reference (0–10 bar Example)

| Span % | Loop Current (mA) | Pressure (bar) | Pressure (MPa) | Pressure (PSI) |
| :---: | :---: | :---: | :---: | :---: |
| 0% | 4.00 mA | 0.00 | 0.000 | 0.00 |
| 25% | 8.00 mA | 2.50 | 0.250 | 36.26 |
| 50% | 12.00 mA | 5.00 | 0.500 | 72.52 |
| 75% | 16.00 mA | 7.50 | 0.750 | 108.78 |
| 100% | 20.00 mA | 10.00 | 1.000 | 145.04 |

### Maximum Allowable Loop Load Resistance
```text
R_max (Ohms) = (V_supply - V_min_transmitter) / 0.020 A
```
*Example*: With a `24 VDC` power supply and a transmitter minimum operating voltage of `12 VDC`, `R_max = (24 - 12) / 0.02 = 600 Ω` (including PLC AI shunt resistor + cable resistance).

---

## 2. Ratiometric 0.5–4.5 V Output & MCU ADC Counts

For 5 VDC ratiometric OEM pressure sensors (`0.5 V` = 0% span, `4.5 V` = 100% span):

```text
P = P_min + ((V_out - 0.5) / 4.0) * (P_max - P_min)
```

- **Fault / Open-Circuit Diagnostic Bands**: `< 0.25 V` (short/open wire) or `> 4.75 V` (over-range/short to Vcc).
- **12-bit ADC (0–4095 @ 5.0 V ref)**: `0.5 V ≈ 410 counts`, `4.5 V ≈ 3686 counts`.

---

## 3. Hydrostatic Liquid Level & Unit Conversion Quick Reference

```text
P = ρ × g × h
```
For clean water at 20 °C (`ρ = 1,000 kg/m³`, `g = 9.80665 m/s²`):
- `1.00 mH₂O` = `9.80665 kPa` ≈ `0.0981 bar` ≈ `1.422 PSI`
- `10.00 mH₂O` = `98.07 kPa` ≈ `0.981 bar` ≈ `14.22 PSI`
- `1 MPa` = `10 bar` = `1,000 kPa` = `145.0377 PSI`

For liquids with specific gravity `SG ≠ 1.0` (e.g., diesel `0.84`, brine `1.25`):
```text
h_actual = h_water_reading / SG
```

---

## 4. Field Engineering Guides & Product Catalogs

- **Signal & Wiring**: [4–20 mA vs. 0–10 V vs. RS-485 Selection Guide](https://global.yufavor.com/en/resources/blog/4-20ma-vs-0-10v-vs-rs485-pressure-transmitter-guide) | [RS-485 Modbus RTU Wiring Guide](https://global.yufavor.com/en/resources/blog/rs485-modbus-rtu-pressure-transmitter-wiring-guide)
- **Mechanical & Threads**: [G1/4 vs. 1/4 NPT vs. M20×1.5 Process Thread Guide](https://global.yufavor.com/en/resources/blog/g1-4-vs-1-4-npt-vs-m20x1-5-pressure-sensor-threads)
- **Fluid Control Valves**: [Electric Solenoid Valve Selection Guide](https://global.yufavor.com/en/resources/blog/electric-solenoid-valve-selection-guide) | [Industrial & Automotive Solenoid Valves](https://global.yufavor.com/en/products/valves)
- **Industrial Sensors**: [Industrial Pressure Transmitters](https://global.yufavor.com/en/products/pressure-transmitters) | [Submersible Level Transmitters](https://global.yufavor.com/en/products/level-transmitters)
