<p align="center">
  <a href="README.md">Русский</a> | <b>English</b>
</p>

<p align="center">
  <img width="550" alt="Logo Well" src="https://github.com/user-attachments/assets/b64d3e22-7ddb-4dc3-8588-891a6515b87e"/>
</p>

![Status](https://img.shields.io/badge/status-Work_in_Progress-orange?style=for-the-badge)
![Loader](https://img.shields.io/badge/loader-Minecraft_NeoForge-blue?style=for-the-badge)
![Release](https://img.shields.io/badge/downloads-Coming_Soon-lightgrey?style=for-the-badge)

**Well Drilling** is a realistic oil & gas well drilling engineering simulator for Minecraft, built with full survival gameplay in mind.

No "magic boxes" that simply mine blocks underneath for energy: you have to lay out a wellpad following safety rules, assemble the drilling rig, control drilling parameters from the driller's console, monitor mud circulation and weight, prevent kicks and stuck pipe incidents, and after hitting the reservoir — case, cement, and complete the well.

> 🚧 **Project Status:** the mod is under active development.

---

## ⚙️ Implemented Features

### 🏗️ 3D Wellpad Design & Rig Assembly
* **Step-by-step wellpad layout:** wellhead selection → choke manifold & flare line placement with safety distance checks → informational signage installation.
* **Rig project customization**
* **Full dismantling:** tearing down the derrick after completion while leaving the casing head on the wellhead.

### 🔩 Drilling, Tripping & Drill String Operations
* **Animated 3D rig:** Top Drive, drawworks, crown block, traveling block, and rotating drill string.
* **Driller's console:** manual Weight on Bit (WOB) and RPM control, torque and Rate of Penetration (ROP) monitoring.
* **Geology & wear:** changing rock formations with depth, drill bit wear, and **stuck pipe** risk on excessive torque (with pipe working / freeing mechanics).
* **Wellhead operations:** hydraulic power tong for making up and breaking out pipes, slips, hook, and fingerboard setback for 27-meter stands.
* **Roughnecks (NPCs):** assistants on the rig floor and catwalk automating routine pipe connection operations.

### 🔄 Mud Circulation System (3 Stages of Solids Control)

### 🚨 Hazards, Well Control & Completion
* **Well kicks & blowouts:** when hydrostatic pressure drops below formation pressure, the alarm siren triggers and an open blowout timer starts.
* **Well kill operations:** sealing the wellhead with the **BOP (Blowout Preventer)**, bleeding pressure through the choke manifold to the **flare pit**, and weighting up the drilling mud.
* **Lost circulation:** risk of fracturing the formation and losing mud when exceeding the fracture gradient.
* **Well completion:** running casing → cementing → perforation → installing a Christmas tree and selling extracted oil.

---

## 🎬 Mechanics Showcase

<details>
<summary><b>1. Rig assembly process</b></summary>

https://github.com/user-attachments/assets/0c26ba8a-32b3-4eed-876e-1b922829b157

</details>

<details>
<summary><b>2. Driller and roughneck operations at the wellhead</b></summary>

https://github.com/user-attachments/assets/ee66a911-94d4-4e14-9f6b-a4a364496c71

</details>

<details>
<summary><b>3. Mud circulation system: shale shakers and hydrocyclones</b></summary>

https://github.com/user-attachments/assets/55851543-4024-42f4-a665-13453b908648

</details>

<details>
<summary><b>4. Well kick, flare ignition</b></summary>

https://github.com/user-attachments/assets/123212b5-1574-4e9f-8340-9f414fc00890

</details>

<details>
<summary><b>5. Trading with the broker villager</b></summary>

<img width="1920" alt="2026-12-08_00 06 55" src="https://github.com/user-attachments/assets/3f3bcf84-b8fe-412b-af22-4a4cd1793c99"/>

</details>

---

## 🗺️ Roadmap

- [ ] Continue improving the drilling process by adding new mechanics
- [ ] Crafting recipes and balanced progression for survival mode
- [ ] Refining rig equipment
- [ ] Full localization
- [ ] Improving the current economy

---

## 🛠️ About Development
This is my first Minecraft mod. I am not a programmer — the Java code is written by AI, while my part of the work is drilling engineering accuracy, mechanics design, 3D models, and in-game testing. Advice and new ideas are always welcome in [Discussions](../../discussions).
