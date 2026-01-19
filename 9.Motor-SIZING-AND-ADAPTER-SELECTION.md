# Motor Sizing Calculations
## Wire copper diameter
- d=2\mathrm{\  mm}
## Bend radius
- R=19.51\mathrm{\  mm}=0.01951\mathrm{\  m}
## Lever arm length
- L=34.374\mathrm{\  mm}=0.034374\mathrm{\  m}
## Gear ratio
- G=\frac{24}{18}\approx 1.33
## Efficiencies
- Contact efficiency \eta _{\mathrm{contact}}=0.85
- Gear efficiency \eta _{\mathrm{gear}}\approx 0.9
## Safety factor
- SF = 2
## Copper yield strength
- \sigma _y=80\mathrm{\  MPa}=80\mathrm{\  N/mm^{\mathnormal{2}}}
## Plastic section modulus
- Z_p=\frac{\pi d^3}{32}=\frac{\pi \cdot 8^3}{32}=0.785\mathrm{\  mm^{\mathnormal{3}}}
## Plastic bending moment
- M_p=\sigma _y\cdot Z_p\approx 80\cdot 0.785=62.8\mathrm{\  N·mm}
## Torque at bending shaft
- T_{\mathrm{shaft}}=\frac{M_p\cdot L}{R}=\frac{0.0628\cdot 0.034374}{0.01951}\approx 0.111\mathrm{\  Nm}
## Required torque with losses and safety
- T_{\mathrm{req}}=\frac{T_{\mathrm{shaft}}\cdot \mathrm{SF}}{\eta _{\mathrm{contact}}}=\frac{0.111\cdot 2}{0.85}\approx 0.261\mathrm{\  Nm}

# Motor Torque and Selection
Motor torque required
- T_{\mathrm{motor}}=\frac{T_{\mathrm{load}}}{G\cdot \eta _{\mathrm{gear}}}=\frac{0.261}{1.33\cdot 0.9}\approx 0.218\mathrm{\  Nm}\approx 0.22\mathrm{\  Nm}\approx 2.2433\mathrm{\  kg·cm}
Selected motor
- Nema 17 (rated 4 kg·cm)

# Feeder Motor
Pulley radius
- r=11\mathrm{\  mm},D=22\mathrm{\  mm}
Tension force
- F=15\mathrm{\  N}
Torque
- T=F\cdot r=15\cdot 0.011=0.165\mathrm{\  Nm}\approx 1.68\mathrm{\  kg·cm}
With safety factor
- T=1.68\cdot 2=3.36\mathrm{\  kg·cm}
Selected motor
- Nema 17

# Pinion Lift Torque
Pinion specs
- 1.5 module, 18 teeth
- d=27\mathrm{\  mm},r_p=13.5\mathrm{\  mm}
Lift force
- F=\mathrm{mass}\cdot g=0.074\cdot 9.81=0.726\mathrm{\  N}
Ideal torque
- T_{\mathrm{ideal}}=F\cdot r_p=0.726\cdot 0.0135\approx 0.0098\mathrm{\  Nm}
Required torque with safety and efficiency
- T_{\mathrm{req}}=\frac{T_{\mathrm{ideal}}\cdot \mathrm{SF}}{\eta }=\frac{0.0098\cdot 2}{0.75}=0.0261\mathrm{\  Nm}\approx 0.27\mathrm{\  kg·cm}
Selected motor
- MG995 servo (for firm holding)

# Adapter Selection
Nema 17 motors
- 2 motors, 1.2 A per coil @ 12 V
- Total current: 2.4\mathrm{\  A}\cdot 1.5=3.6\mathrm{\  A}
- Selected: 2 × 12 V 2 A adapters
DRV8825 boards and LEDs
- Selected: 1 × 5 V 2 A adapter
MG995 servo motor
- Selected: 1 × 5 V 2 A adapter
Total adapters
- 2 × 12 V 2 A
- 2 × 5 V 2 A


