# Engine Overview — Design Notes

## Assembly Summary

This is a 4-cylinder, inline, 4-stroke internal combustion engine assembly created as part of a mechanical engineering coursework project. The model focuses on the core reciprocating assembly — the components that directly convert combustion energy into rotational output.

---

## Component Details

### 1. Piston
- **Function:** Receives combustion pressure and transmits force to the connecting rod via the wrist pin
- **Design Features:**
  - Flat-top crown (suitable for naturally aspirated engines)
  - Three ring grooves — top two for compression rings, bottom for oil control ring
  - Wrist pin bosses with full-floating pin bore
  - Slipper skirt design for reduced friction
- **Typical Material:** Hypereutectic aluminium alloy (low thermal expansion)

### 2. Piston Rings (3 per piston × 4 pistons = 12 total)
- **Ring 1 (Top Compression Ring):** Primary sealing against combustion gases
- **Ring 2 (Second Compression Ring):** Secondary gas seal + helps oil control
- **Ring 3 (Oil Control Ring):** Scrapes excess oil from cylinder walls, returns it to sump
- **Gap:** Each ring has a gap to allow thermal expansion inside the cylinder bore

### 3. Connecting Rod
- **Function:** Links the piston (via small end / wrist pin) to the crankshaft (via big end / crank pin)
- **Design Features:**
  - I-beam shank cross-section — maximizes strength-to-weight ratio
  - Small end: plain bush bearing for wrist pin
  - Big end: split design with cap bolts, plain shell bearings for crank pin
- **Typical Material:** Forged 4340 steel or titanium (high-performance applications)

### 4. Crankshaft
- **Function:** Converts reciprocating piston motion into continuous rotation
- **Design Features:**
  - 4-throw configuration for a 4-cylinder inline engine
  - Main journals run in the engine block's main bearings
  - Crank pins (rod journals) connect to each connecting rod big end
  - Counterweights balance the rotating assembly, reducing vibration
  - Output shaft (power take-off) transfers torque to transmission
- **Firing Order (typical inline-4):** 1-3-4-2
- **Typical Material:** Forged microalloyed steel; cast nodular iron for lower-spec engines

---

## Design Considerations

**Stroke-to-Bore Ratio:** Affects torque characteristics and engine speed range  
- Square engine (S/B ≈ 1): balanced performance  
- Over-square (S/B < 1): higher RPM, suitable for sports applications  
- Under-square (S/B > 1): more low-end torque  

**Compression Ratio:** Ratio of cylinder volume at BDC vs TDC  
- Typical petrol engines: 9:1 to 12:1  
- Higher CR → more thermal efficiency, but risks knock  

**Connecting Rod Ratio (L/R):** Rod length ÷ crank radius  
- Higher ratio → reduced side thrust on cylinder walls → lower friction  
- Typical range: 3.0 to 3.5  

---

## Future Work / Potential Extensions
- Add cylinder block, head, valvetrain (camshaft, valves, rocker arms)
- Add lubrication system (oil pump, galleries)
- Import to ANSYS for stress analysis under combustion loads
- Run kinematic simulation (motion study in SolidWorks)
- Add cooling jacket for thermal analysis
