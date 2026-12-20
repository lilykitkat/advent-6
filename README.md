# advent day 6

this is an LED chaser PCB. it uses the NE555 timer IC and the 4017 IO expander to blink LEDs. it has 10 LEDs.

supply 5V through the pin headers (labeled J1, `+` indicates 5V and `-` indicates GND) to power it.

the logo (in silkscreen) and PCB shape are both made in Desmos.


# BOM

Designator|Footprint|Quantity|Value|Total Price
---|---|---|---|---
C1|CP_Radial_D5.0mm_P2.00mm|1|0.01u|$0.01
C2|C_Disc_D7.5mm_W2.5mm_P5.00mm|1|1u|$0.02
C3|C_Disc_D3.0mm_W1.6mm_P2.50mm|1|0.1u|$0.01
"D0, D1, D2, D3, D4, D5, D6, D7, D8, D9"|LED_D3.0mm|10|LED|$0.20
J1|PinHeader_1x02_P2.54mm_Vertical|1|Conn_01x02_Socket|$0.15
"R1, R2"|R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal|2|1K|$0.03
R3|R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal|1|470R|$0.015
RV1|Potentiometer_Vishay_T93YA_Vertical|1|50K|$0.28
U1|DIP-8_W7.62mm|1|NE555P|$0.25
U2|N16|1|4017|$0.60

**Component total:** $1.57 per board

> [!NOTE]
> Prices are from [Tayda Electronics](https://www.taydaelectronics.com) listings, looked up December 2026. J1 is the price of a 40-pin strip to snap 2 pins from. Resistors are sold in multiples of 10. RV1 is priced as a generic 3296W trimmer.

**PCB Price from JLCPCB (not including components/PCBA):** $2.00 for 5 PCBs









![3D render](3d.png)
![PCB](pcb.png)
![Schematic](schematic.png)


