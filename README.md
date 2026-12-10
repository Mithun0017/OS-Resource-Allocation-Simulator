<div align="center">

# 🖥️ OS Resource Allocation Simulator

### Visualize CPU Scheduling Algorithms — right in your browser

An interactive, zero-dependency simulator that turns abstract CPU scheduling theory into a live, color-coded Gantt chart with instant performance metrics.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)

</div>

---

## 📖 About

Textbook descriptions of CPU scheduling are easy to read and hard to *feel*. This simulator lets you define your own set of processes, pick an algorithm, and instantly see:

- **who** gets the CPU, **when**, and **for how long** (Gantt chart),
- **how well** the algorithm performed (average waiting & turnaround time),
- **why** — via a per-process breakdown you can trace by hand.

It runs entirely client-side: no server, no build step, no installs. Open `os_resource_allocation_simulator.html` and start experimenting.

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| ⚙️ | **4 scheduling algorithms** | FCFS, SJF, Priority, and Round Robin |
| 🧩 | **Custom workloads** | Add or remove processes with your own name, arrival time, burst time, and priority |
| 🎨 | **Color-coded Gantt chart** | Time-scaled blocks with start/end markers for every execution segment |
| 📊 | **Live metrics** | Average Waiting Time, Average Turnaround Time, total processes |
| 🧾 | **Process table** | Completion, turnaround, and waiting time for each process |
| ⏱️ | **Adjustable time quantum** | Tune Round Robin and watch responsiveness vs. overhead change |
| 🌗 | **Glassmorphism UI** | Clean gradient interface that works on desktop and tablet |
| 🪶 | **Featherweight** | Under 1 MB, pure HTML + CSS + JavaScript |

---

## 🧠 Algorithms Implemented

| Algorithm | Type | Selection rule | What it demonstrates |
|---|---|---|---|
| **FCFS** — First Come First Serve | Non-preemptive | Earliest arrival | Simplicity, and the **convoy effect** |
| **SJF** — Shortest Job First | Non-preemptive | Smallest burst time | Minimum average waiting time |
| **Priority Scheduling** | Non-preemptive | Smallest priority number = highest priority | Importance-based allocation and **starvation** |
| **Round Robin** | Preemptive | Fixed time quantum, rotating queue | Fairness, time-sharing, context-switch trade-offs |

> 💡 **Tip:** Try a workload with one very long process arriving first, then compare FCFS vs. SJF to see the convoy effect disappear.

---

## 🖼️ Screenshots

> Replace these placeholders with your own screenshots (e.g. in a `/screenshots` folder).

| FCFS Output | SJF Output |
|:---:|:---:|
| ![Input](screenshots/1.png) | ![FCFS](screenshots/2.png) |

| Priority Output | Round Robin Output |
|:---:|:---:|
| ![Priority](screenshots/3.png) | ![Round Robin](screenshots/4.png) |

---

## 🚀 Getting Started

### Run locally

```bash
# 1. Clone the repository
git clone https://github.com/Mithun0017/OS-Resource-Allocation-Simulator.git

# 2. Move into the project folder
cd OS-Resource-Allocation-Simulator

# 3. Open it in your browser
#    macOS:   open os_resource_allocation_simulator.html
#    Linux:   xdg-open os_resource_allocation_simulator.html
#    Windows: start os_resource_allocation_simulator.html
```

That's it — no `npm install`, no build step.

---

## 🕹️ How to Use

1. **Choose an algorithm** from the dropdown.
2. *(Round Robin only)* set the **time quantum**.
3. **Add processes** — name, arrival time, burst time, priority — or use the three pre-loaded samples.
4. Click **▶ Simulate**.
5. Read the **metrics cards**, study the **Gantt chart**, and trace the numbers in the **process table**.
6. Click **Reset** to restore the default workload.

### Example — default workload

| Process | Arrival | Burst | Priority |
|:---:|:---:|:---:|:---:|
| P1 | 0 | 5 | 2 |
| P2 | 1 | 3 | 1 |
| P3 | 2 | 8 | 3 |

**FCFS / SJF / Priority** on this workload:

| Process | Completion | Turnaround | Waiting |
|:---:|:---:|:---:|:---:|
| P1 | 5 | 5 | 0 |
| P2 | 8 | 7 | 4 |
| P3 | 16 | 14 | 6 |

📉 **Average Waiting Time = 3.33 · Average Turnaround Time = 8.67**

Gantt chart: `| P1 (0–5) | P2 (5–8) | P3 (8–16) |`

---

## 🏗️ Architecture

The app is a simple three-tier, fully client-side design:

```
┌──────────────────────────────────────────────┐
│  Presentation Tier  (HTML + CSS)             │
│  Input forms · Gantt chart · Metrics · Table │
└───────────────────────┬──────────────────────┘
                        │
┌───────────────────────▼──────────────────────┐
│  Simulation Tier  (JavaScript)               │
│  Virtual clock · Ready queue · Scheduler     │
│  FCFS │ SJF │ Priority │ Round Robin         │
└───────────────────────┬──────────────────────┘
                        │
┌───────────────────────▼──────────────────────┐
│  Data Tier  (JS objects & arrays)            │
│  Process definitions · Computed results      │
└──────────────────────────────────────────────┘
```

**Simulation flow:** `Input → Virtual clock starts at 0 → Select next process by policy → Record execution segment → Compute CT / TAT / WT → Render Gantt + metrics`

### Formulas used

```
Turnaround Time = Completion Time − Arrival Time
Waiting Time    = Turnaround Time − Burst Time
```

---

## 📁 Project Structure

```
os-resource-allocation-simulator/
├── docs/Project_Report.pdf
├── os_resource_allocation_simulator.html        # UI, styles, and simulation logic (single file)
├── screenshots/      # Images used in this README
└── README.md
```

---

## 👨‍💻 Author / Developer

<div align="center">

**Mithun**

[![GitHub](https://img.shields.io/badge/GitHub-Mithun0017-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mithun0017)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mithun0017-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/Mithun0017)
[![X](https://img.shields.io/badge/X-mithun1710-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/mithun1710)
[![Instagram](https://img.shields.io/badge/Instagram-_mithun0017-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/_mithun0017)
[![Email](https://img.shields.io/badge/Email-mithun200617@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mithun200617@gmail.com)

</div>

---

<div align="center">

⭐ **If this project helped you understand CPU scheduling, consider giving it a star!** ⭐

</div>
