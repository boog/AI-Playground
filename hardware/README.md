# Motion-Controlled Light Switch Hardware

PCB designed to fit inside a standard US single-gang electrical box and mount using a normal Decora/toggle switch cover plate.

**Board size**: 70 mm × 115 mm  
**Mounting**: Standard yoke holes (60.325 mm centers)

## Pinout (matches main.c)
- PD2 (INT0) → PIR Motion Sensor (HC-SR501 or AM312)
- PD3 (INT1) → Push button (active low, internal pull-up)
- PB0 → Relay control (via NPN + flyback diode)
- PB1 → Optional status LED

## Power
- HLK-PM01 (isolated 120 VAC → 5 VDC)
- Maintain ≥ 8 mm clearance between high-voltage and low-voltage sections

## Safety
This project switches 120 V AC mains. Use proper fusing, strain relief, and test thoroughly before installation.