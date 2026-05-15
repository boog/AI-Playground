Power Input:
- 120 VAC → HLK-PM01 module (AC pins) → 5V output
- Add 1A fuse and MOV on AC side
- 5V rail: 100 µF electrolytic + 0.1 µF ceramic

MCU:
- ATmega128A-AU (TQFP-64)
- 16 MHz crystal between XTAL1/XTAL2 with 22 pF caps
- RESET pin: 10 kΩ pull-up to 5V + 100 nF cap to GND
- Decoupling: 100 nF on each VCC pin

Inputs:
- Motion: HC-SR501 OUT → PD2 (INT0), add 100 nF to GND
- Button: Tactile switch between PD3 and GND (active low)

Output:
- PB0 → 1 kΩ resistor → 2N3904 base
- 2N3904 collector → Relay coil (SRD-05VDC)
- Flyback diode (1N4007) across relay coil
- Relay contacts switch 120 VAC load

ISP Programming Header (6-pin):
- 1: MISO, 2: VCC, 3: SCK, 4: MOSI, 5: RST, 6: GND

Board Outline: Rectangle 70×115 mm with two mounting tabs at standard switch positions (60.325 mm vertical centers).