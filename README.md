<h1 align="center">Muhammet Furkan Özbek</h1>

<p align="center">
  <b>From autonomous drones to LoRa nodes: I build hardware that senses, and software that acts on it.</b><br>
  Electronics &amp; Communication Engineering @ Kocaeli University 🇹🇷<br>
  Maintenance Engineering Intern @ Prometeon Tyre Group
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/furrkanozbek/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
</p>

```c
typedef struct {
    const char *name, *flew, *building, *training;
} engineer_t;

const engineer_t furkan = {
    .name     = "Muhammet Furkan Özbek",
    .flew     = "an autonomous UAV at SUAS 2024, USA",
    .building = "a LoRa + LTE irrigation network on STM32",
    .training = "models that predict battery health",
};
```

## 🛩️ KOU Storm UAV

**Software Team Lead, 2022–2024.** Led a 5-person team building autonomous flight, image processing and core flight software. We qualified for SUAS 2024 in Maryland, USA, and flew there.

**Team Leader, 2024–2025.** Led the design and development of a UAV powered by a hydrogen fuel cell (PEMFC). Presented our poster on hydrogen fuel cell integration and storage at IHTEC 2025.

## 🌱 LoRa irrigation network

Three STM32 boards that measure the soil and open the valve. *In development.*

```mermaid
flowchart LR
    S["Sensor node<br/>STM32L031<br/>pH, moisture, temperature"] -- "LoRa 434 MHz" --> G["Gateway<br/>STM32G431"]
    G -- "LoRa 434 MHz" --> V["Valve node<br/>STM32L031<br/>12 V solenoid"]
    G -- "LTE" --> C(("Network"))
```

## 🔋 Machine learning for Li-ion batteries

Estimating charge (SoC), health (SoH) and remaining life (RUL). *Two-person term project.*

| Task | Data | Error |
|---|---|---|
| SoC | Our own battery model | 0.41–0.47% |
| SoC | NASA cells, unseen test cell | 2.8–4.1 points |
| SoH | NASA cells, unseen test cell | 1.59–1.73 points |
| RUL | NASA cells, unseen test cell | about 12 cycles |

The test cell is never seen in training. That makes the numbers less flattering and more honest.

## 🏭 In industry

- **Prometeon Tyre Group**, Maintenance Engineering Intern, 2025–present: breakdown data analysis with SQL and Dremio, and the move to a new maintenance management system
- **Anadolu Isuzu**, Intern, 2023: built an AI project for automating technical reports in a team of four, and pitched it to the general manager

## 🧰 Toolbox

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![VHDL](https://img.shields.io/badge/VHDL_%C2%B7_FPGA-6A1B9A?style=flat-square)
![LoRa](https://img.shields.io/badge/LoRa_%C2%B7_LTE-2E7D32?style=flat-square)
![PCB](https://img.shields.io/badge/PCB_design-B87333?style=flat-square)

## 💙 Off the bench

Fellow at Faydasıçok Vakfı, where I helped plan its 10th-anniversary youth summit. I also helped build a school library in Hatay after the 2023 earthquakes.
