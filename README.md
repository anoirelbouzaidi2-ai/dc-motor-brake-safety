# DC Motor Brake Safety Module

Personal project: a passive, compact module that automatically brakes a DC motor as soon as the power supply is cut, with no microcontroller and no external energy.

## Principle

A motor that is still spinning acts as a generator. When power is present, a changeover relay isolates the braking resistor and the motor runs normally. When power disappears, the relay falls back by itself and connects the resistor across the motor, dissipating its energy and braking it. A series diode prevents the generated voltage from re-energizing the relay coil — the key problem found and fixed during design.

## Design targets

- 24 V supply, motor current up to 3 A
- Fully passive circuit, no control electronics
- 10 Ω braking resistor, 50 W peak during braking
- PCB 20 × 30 mm, total height under 15 mm

## Work done

- Circuit design and component selection (relay, Schottky diode, braking resistor)
- Sizing calculations: braking current, peak power, braking time and dissipated energy
- KiCad schematic and PCB layout, with components split across both faces to meet the height constraint
- Simulation to verify calculations
- Limits and next steps documented honestly in the report

## Documents

- `docs/Projet_frein_moteur_EL_BOUZAIDI.pdf` — full report with schematic, PCB, calculations and simulation.

## Author

Anouar EL BOUZAIDI — ENIB engineering student, embedded systems and mechatronics.
