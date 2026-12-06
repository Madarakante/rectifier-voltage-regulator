# Adjustable Voltage Regulator

> An LM317-based adjustable DC-DC converter that accepts 12V input and outputs a continuously adjustable 1.25V to 12.8V, with full bridge rectification, reverse polarity protection, and thermal management for up to 1.5A load current.

`PROJ-02 · PCB · Power · 2026`

**Tags:** `PCB` · `Power`

![Adjustable Voltage Regulator](images/regulator-3d-render.png)

- **Type:** Personal build
- **Input:** 12V DC (AC or DC)
- **Output:** 1.25V – 12.8V adjustable
- **Status:** MVP prototype built · Testing

## The idea

I needed a reliable, adjustable power supply for prototyping various electronics projects. Rather than buying a commercial bench supply, I designed a compact regulator board based on the classic LM317 linear regulator, a chip that's been a staple in power electronics for decades. The goal was a simple, robust circuit that could handle both AC and DC input sources via a bridge rectifier, with a potentiometer for smooth, continuous voltage adjustment.

> // goal: a breadboard-friendly regulator with clean output, proper filtering, and thermal headroom.

## Circuit design

The design follows the standard LM317 configuration with a few key additions. The input stage features a B40C1500G bridge rectifier, which provides reverse polarity protection whether you're feeding in AC from a transformer or DC from a wall wart, either polarity works correctly. This is followed by a 1000µF bulk capacitor for ripple smoothing.

The LM317's output voltage is set by the ratio of R1 (240Ω, fixed) and R2 (2.5kΩ potentiometer). With this combination, the output sweeps from the LM317's minimum 1.25V reference up to nearly the input voltage minus dropout. Protection diodes (1N4002) are placed across both the input-output and output-adjust terminals to prevent capacitor discharge from damaging the regulator during power-down.

![KiCad schematic of the LM317 adjustable voltage regulator circuit](images/regulator-schematic.png)

*FIG 1: Full schematic: bridge rectifier, LM317 regulator, and output filtering*

![PCB layout showing copper traces and component placement](images/regulator-pcb-layout.png)

*FIG 2: PCB layout with wide power traces for thermal management*

## Key components

**LM317T**: The heart of the circuit. A 1.5A adjustable linear regulator in a TO-220 package, mounted to a heatsink for thermal dissipation. With proper heatsinking, it can safely deliver full current across the entire voltage range.

**B40C1500G bridge rectifier**: A 4A, 1500V bridge that handles both AC and DC input seamlessly. Its forward voltage drop (~1.4V) is accounted for in the input voltage headroom calculations.

**Capacitor network**: 1000µF electrolytic for input bulk filtering, 0.1µF ceramic for high-frequency decoupling at the regulator input, 10µF at the adjust pin for ripple rejection, and 1µF output capacitor for transient response.

![Animated simulation showing voltage output adjustment from 1.25V to 12.8V](images/regulator-simulation.gif)

*FIG 3: Proteus simulation: output voltage sweeps from 1.25V to 12.8V as potentiometer adjusts*

## Thermal considerations

Linear regulators waste the voltage difference as heat: at 12V input and 3.3V output at 1A, the LM317 dissipates nearly 9W. The TO-220 heatsink footprint on the PCB ensures thermal headroom for moderate loads. For sustained high-current operation at large voltage drops, external airflow or a larger heatsink would be advisable, a limitation inherent to any linear design versus a switching regulator.

## Design choices

I chose a linear regulator over a switching converter deliberately for this project. Yes, it's less efficient, but the output is inherently quiet: no switching noise, no EMI concerns, no inductor selection headaches. For powering sensitive analog circuits, audio gear, or MCU prototyping where you just need a clean, adjustable rail, a linear regulator remains the simpler and cleaner choice.

The wide copper pours on the PCB serve double duty: they carry current efficiently and act as heatsinking planes, spreading thermal energy away from the TO-220 package.

## MVP prototype

The first functional build is up and running on perfboard. This is a stripped-down prototype, no bridge rectifier or full protection circuitry yet, just the core LM317 regulator, potentiometer for voltage adjustment, input and output filtering caps, and a screw terminal for easy hookup. It's the "does it actually work?" stage before committing to the final PCB.

> // MVP: LM317 + pot + caps on perfboard. Bridge rectifier and protection diodes come in the next revision.

![MVP prototype board showing LM317 regulator, potentiometer, and capacitors on perfboard](images/regulator-mvp-front.jpg)

*FIG 4: MVP prototype , LM317 regulator with potentiometer and electrolytic caps on perfboard*

![Alternate angle of the MVP prototype showing component layout and wiring](images/regulator-mvp-angle.jpg)

*FIG 5: Alternate angle , screw terminal input, hand-soldered wiring, and component placement*

## What's next

With the core regulator verified on the bench, the next step is adding the bridge rectifier and protection diodes, then laying out the final PCB with proper copper pours for thermal management. Load testing at various voltage/current combinations will confirm the simulation matches reality.

## Specifications

**Regulator**
- **IC:** LM317T (TO-220)
- **Type:** Linear, adjustable
- **Max current:** 1.5A (with heatsink)

**Voltage**
- **Input:** 12V DC (or AC via bridge)
- **Output range:** 1.25V – 12.8V adj
- **Ripple rejection:** ~80dB

**Protection**
- **Input:** Bridge rectifier (B40C1500G)
- **Diodes:** 1N4002 ×2 (discharge protection)
- **Thermal:** TO-220 heatsink

**Board**
- **Size:** Compact (hand-solder friendly)
- **CAD:** KiCad
- **Simulation:** Proteus ISIS

## Files
| File | Description |
| --- | --- |
| `.gitignore` | Git ignore rules |
| `README.md` | This file |
| `Rectifier-voltage regulator.kicad_pcb` | PCB layout |
| `Rectifier-voltage regulator.kicad_prl` | Local editor settings |
| `Rectifier-voltage regulator.kicad_pro` | KiCad project |
| `Rectifier-voltage regulator.kicad_sch` | Schematic |

---

*Source files for this project. The files in this repository are the source of truth — open them in the tool listed above to inspect or edit the design.*
