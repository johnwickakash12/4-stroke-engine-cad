# 🔧 4-Stroke IC Engine — CAD Assembly

> Full mechanical assembly of a 4-cylinder, 4-stroke internal combustion engine modeled in **SolidWorks 2025** and rendered in **KeyShot Studio Pro**.

---

## 📸 Renders

| Assembly | Crankshaft |
|----------|-----------|
| ![Assembly Overview](renders/assembly-overview.jpg) | ![Crankshaft](renders/crankshaft.jpg) |

| Pistons | Connecting Rods | Piston Rings |
|---------|----------------|--------------|
| ![Pistons](renders/pistons.jpg) | ![Connecting Rods](renders/connecting-rods.jpg) | ![Piston Rings](renders/piston-rings.jpg) |

---

## 📁 Repository Structure

```
4-stroke-engine-cad/
├── CAD/
│   └── assembly-4s-engine.igs     # Full assembly — IGES format (universal)
├── renders/
│   ├── assembly-overview.jpg      # Piston + crankshaft assembly view
│   ├── crankshaft.jpg             # Isolated crankshaft render
│   ├── pistons.jpg                # 4x pistons render
│   ├── connecting-rods.jpg        # 4x connecting rods render
│   └── piston-rings.jpg           # Piston ring sets render
├── docs/
│   └── engine-overview.md         # Component breakdown & design notes
└── README.md
```

---

## ⚙️ Components

| Component | Qty | Material (Design) | Notes |
|-----------|-----|--------------------|-------|
| Piston | 4 | Aluminium Alloy | Includes wrist pin bore |
| Connecting Rod | 4 | Forged Steel | I-beam cross-section |
| Piston Rings | 4 sets | Cast Iron | 3 rings per piston |
| Crankshaft | 1 | Forged Steel | 4-throw, counterbalanced |

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| SolidWorks 2025 | Part modeling & assembly |
| KeyShot Studio Pro | Photorealistic rendering |

---

## 📐 Working Principle — 4-Stroke Cycle

The engine operates on the **Otto cycle** with four distinct strokes:

1. **Intake** — Piston moves down; air-fuel mixture enters through open intake valve
2. **Compression** — Both valves closed; piston moves up, compressing the mixture (~8:1 to 12:1 ratio)
3. **Power (Combustion)** — Spark ignites mixture; expanding gases drive piston down, rotating the crankshaft
4. **Exhaust** — Exhaust valve opens; piston moves up, expelling burnt gases

The **crankshaft** converts the reciprocating linear motion of the pistons into rotational motion, with the **connecting rods** acting as the mechanical link between piston and crank pin.

---

## 📂 File Format

The CAD file is exported in **IGES (.igs)** format — an open, vendor-neutral standard compatible with:
- SolidWorks
- CATIA
- Fusion 360
- FreeCAD
- ANSYS (for simulation import)
- Any major CAD/CAE platform

---

## 👤 Author

**Akash** — B.Tech Mechanical Engineering, HNB Garhwal University  
Interests: CAD/CAM, IC Engines, F1 Powertrain Engineering, Green Energy

---

## 📄 License

This project is shared for **educational and portfolio purposes**.  
Feel free to reference or learn from it. Please credit if reused.
