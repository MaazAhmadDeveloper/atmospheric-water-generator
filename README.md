<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a0f1e,100:00b4d8&height=140&text=Atmospheric%20Water%20Generator&fontSize=34&fontColor=ffffff&fontAlignY=40&desc=Harvesting%20Water%20from%20Thin%20Air%20Using%20Thermoelectrics&descAlignY=65&descSize=14" width="100%"/>

<br/>

![Type](https://img.shields.io/badge/Type-Hardware%20Project-0077b6?style=for-the-badge)
![Code](https://img.shields.io/badge/Code-None%20Required-90e0ef?style=for-the-badge)
![Power](https://img.shields.io/badge/Power-12V%205A%20DC-red?style=for-the-badge)
![Peltier](https://img.shields.io/badge/Module-TEC1--12710-00b4d8?style=for-the-badge)

### AI Powered Digital Innovation Expo 2026
**Green International University** · Department of Computer Science<br/>
Course: Digital Logic Design · 📅 14 December 2026

[🌊 Overview](#-overview) • [🔧 Our Modifications](#-our-modifications) • [⚙️ How It Works](#️-how-it-works) • [🔩 Components](#-components) • [🛠️ Build Steps](#️-build-steps) • [🙏 Credits](#-credits)

</div>

---

## 🌊 Overview

This project is a mini **Atmospheric Water Generator (AWG)** that extracts moisture from ambient air and turns it into liquid water. It needs **no programming**, only electronics and thermodynamics.

It uses the **Peltier (thermoelectric) effect** to cool a surface below the **dew point**, so water vapour condenses and drips into a container.

```
🌫️ Humid Air  ──►  🌀 Fan  ──►  ❄️ Cold Heatsink  ──►  💧 Droplets  ──►  🪣 Container
```

**Objective:** to build a functional, low-cost AWG as a proof of concept for off-grid water harvesting.

> This project is adapted from [Huda Usman's atmospheric-water-generator](https://github.com/huda-usman/atmospheric-water-generator). See [Credits](#-credits).

---

## 🔧 Our Modifications

| Item | Original Project | Our Version |
|:-----|:-----------------|:------------|
| Peltier module | TEC1-12706 (6A class) | **TEC1-12710** (10A class) |
| Power supply | 12V DC | **12V 5A (60W) DC adapter** |

The TEC1-12710 has a higher current and heat-pumping rating than the TEC1-12706. Actual performance depends on the current the adapter can supply and on how well the hot side is cooled.

---

## 📸 Gallery

<div align="center">

| Front View | Side View | Close-up |
|:---:|:---:|:---:|
| <img src="images/Img_1.jpg" width="220"/> | <img src="images/Img_2.jpg" width="220"/> | <img src="images/Img_3.jpg" width="220"/> |

</div>

---

## ⚙️ How It Works

When current flows through a thermoelectric module, one face becomes cold and the other hot. Moist air touching the cold side drops below the dew point, and water vapour condenses.

| Step | Component | What Happens |
|:----:|:----------|:-------------|
| 1 | Cooling fan | Moves air across the heatsink |
| 2 | Peltier module | Creates a cold side and a hot side |
| 3 | Cold heatsink | Drops below dew point, so moisture condenses |
| 4 | Gravity | Droplets slide down the fins |
| 5 | Container | Collects the water |
| 6 | Hot heatsink | Releases waste heat |

---

## 🔩 Components

| Component | Spec | Role |
|:----------|:-----|:-----|
| Peltier module | **TEC1-12710** | Creates the cold and hot sides |
| Power adapter | **12V 5A DC (60W)** | Powers the system |
| Aluminium heatsinks × 2 | Fin type | Cold: condensation · Hot: heat removal |
| Cooling fan | 12V DC | Provides airflow |
| Thermal paste | Standard | Improves heat transfer |
| Wires | Red / Black | Power connections |
| Stand | 4-legged | Raises the unit above the container |
| Container | Plastic | Collects water |
| Bolts, zip ties, brackets | — | Mechanical assembly |

---

## 🛠️ Build Steps

1. **Prepare the Peltier:** apply a thin, even layer of thermal paste to both faces.
2. **Mount the heatsinks:** one on the cold side and one on the hot side, then secure with bolts.
3. **Attach the fan:** mount it on the hot-side heatsink and connect it to the 12V supply.
4. **Assemble the frame:** fix the unit on the stand, leaving space below for dripping.
5. **Place the container:** position it directly under the cold heatsink fins.
6. **Power on:** connect the adapter and wait for droplets to form.

---

## 📊 Specifications

| Parameter | Value |
|:----------|:------|
| Operating voltage | 12V DC |
| Adapter rating | 5A (60W) |
| Peltier module | TEC1-12710 |
| Method | Thermoelectric cooling below dew point |
| Water output | Depends on humidity and temperature |
| Coding required | None |

---

## ✅ Results

Water droplets form on the cold heatsink and drip into the container. Output depends on:

- **Humidity:** more humid air gives more water
- **Temperature:** affects the dew point and cooling needed
- **Power and heat removal:** the hot side must stay well cooled
- **Run time:** longer running collects more

---

## 🌍 Applications

- Water harvesting research for arid regions
- Off-grid and emergency use (proof of concept)
- Small-scale irrigation experiments
- Teaching the thermoelectric effect

---

## 🚀 Future Improvements

- [ ] Use a higher-current 12V supply suited to the TEC1-12710
- [ ] Add a DHT11/DHT22 humidity and temperature sensor with display
- [ ] Add solar power for off-grid operation
- [ ] Add a water level indicator
- [ ] Design a 3D-printed enclosure

---

## 👥 Team Members

- Muhammad Harris
- Maaz
- Ajwa Tariq
- Maham Gulzar

---

## 🙏 Credits

This project is based on the original **[Water Extractor from Air](https://github.com/huda-usman/atmospheric-water-generator/blob/master/README.md)** by **[Huda Usman](https://github.com/huda-usman)**. The design concept and much of this documentation are adapted from her work.

Our version changes the Peltier module to the TEC1-12710, specifies a 12V 5A adapter, and is presented by our team at Green International University.

---

## 📚 References

- [Original repository by Huda Usman](https://github.com/huda-usman/atmospheric-water-generator)
- [Thermoelectric effect](https://en.wikipedia.org/wiki/Thermoelectric_effect)
- [Atmospheric water generator](https://en.wikipedia.org/wiki/Atmospheric_water_generator)
- [Dew point](https://en.wikipedia.org/wiki/Dew_point)