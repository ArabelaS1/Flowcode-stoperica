# ⏱️ ULTRA-PRECISION CHRONOMETER : FLOWCODE V10
> **Core:** `Real-Time Clock` | **Resolution:** `1ms` | **Interrupts:** `TMR0 Overload` | **Status:** `OPERATIONAL`

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=111827&height=250&section=header&text=STOPWATCH%20PRO&fontSize=80&fontColor=38bdf8&animation=fadeIn&desc=Flowcode%20Industrial%20Timing%20Module&descAlignY=65&descSize=20" width="100%" />

  <br/>

  <p align="center">
    <img src="https://img.shields.io/badge/CPU_LOAD-4%25-00FF00?style=for-the-badge&logo=cpu&logoColor=white" />
    <img src="https://img.shields.io/badge/TIMING_SOURCE-QUARTZ_CRYSTAL-blue?style=for-the-badge&logo=crystal&logoColor=white" />
    <img src="https://img.shields.io/badge/ACCURACY-99.998%25-orange?style=for-the-badge" />
  </p>
</div>

---

## 📟 Live Console Simulation (Virtual LCD)
Ovaj modul koristi **Typing SVG** sa višestrukim linijama koda kako bi simulirao inicijalizaciju i rad štoperice u realnom vremenu.

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=500&color=38BDF8&background=0D1117&center=true&vCenter=true&width=600&height=120&lines=%3E_BOOTING_TIMER_CORE...;%3E_CALIBRATING_OSCILLATOR;%3E_STATUS%3A_WAITING_FOR_START;%3E_00%3A00%3A00%3A000;%3E_CHRONO_ACTIVE_...;%3E_LAP_TIME_RECORDED" alt="Chrono Animation" />
</div>

---

## 🧬 Tehnička Arhitektura (Logic Layers)
Štoperica se ne oslanja na obične `delay` funkcije, već koristi **Timer0 Interrupt** na mikro-nivou.

```mermaid
graph TD
    %% Stilovi za moderan izgled
    classDef hardware fill:#111827,stroke:#38bdf8,stroke-width:2px,color:#fff;
    classDef interrupt fill:#7c3aed,stroke:#c084fc,stroke-width:2px,color:#fff;
    classDef logic fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff;

    A[MASTER START] --> B[Internal Crystal Oscillator]
    B --> C{Timer0 Overflow?}
    C -- 1ms Interrupt --> D[Variable: ms_counter++]
    D --> E{ms_counter == 1000?}
    E -- YES --> F[sec_counter++]
    E -- NO --> G[Scan Start/Stop Button]
    F --> H[Update LCD Buffer]
    G --> I{Button Pressed?}
    I -- YES --> J[Toggle Timer State]
    J --> H

    class A,B hardware;
    class C,D interrupt;
    class E,F,G,H,I,J logic;
