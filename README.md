# 🔒 Deadlock Detection & Avoidance Tool

A desktop GUI tool for learning and experimenting with **deadlock detection** and **deadlock avoidance** in operating systems. Enter your resource and process data, and the tool instantly computes the *Available* and *Need* matrices, runs **Banker's Algorithm**, detects deadlocks, and draws the **Resource Allocation Graph** and **Wait-for Graph**.

Built with **Python** and **Tkinter**. Ships as a single standalone Windows executable (no Python installation needed).

---

## ✨ Features

- **Banker's Algorithm – Safety Check**
  Determines whether the system is in a *safe* or *unsafe* state and prints the **safe sequence** when one exists.
- **Resource Request Handling**
  Simulate a request from a process and see whether it is **GRANTED** or **DENIED** (to stay in a safe state).
- **Deadlock Detection**
  Detects deadlocks from pending requests, reports the **cycle in the wait-for graph**, and suggests **victim processes** (greedy: process holding the most resources first).
- **Live Calculation**
  `Available = Total − Σ Allocation` and `Need = Max − Allocation` update automatically whenever an input cell changes.
- **Graph Visualization**
  Switch between the **Resource Allocation Graph** and the **Wait-for Graph**:
  - Circles = processes, rectangles = resources
  - 🔴 Solid red arrow `R → P` = assignment edge (number = units held)
  - 🟡 Dashed yellow arrow `P → R` = request edge (number = units wanted)
  - Filled dot = allocated instance, hollow dot = free instance
  - Red process circle = deadlocked process
- **Built-in Examples**
  One-click examples: *Safe state (Banker's)*, *Unsafe state (Banker's)*, and *Deadlock (detection)*.
- **Save / Open**
  Save your data to a text file and load it back later.
- **Input Validation**
  Clear error messages for invalid input (e.g. Max < Allocation, Max > Total, Allocation exceeding Total, bad request vectors).

---

## 📥 Download & Run

1. Go to the **[Releases](../../releases)** page (or download `DeadlockTool.zip` from this repository).
2. Extract the zip file.
3. Double-click **`DeadlockTool.exe`**.

> **Requirements:** Windows 10/11 (64-bit). No Python required.
>
> ⚠️ Since the executable is not code-signed, Windows SmartScreen may show a warning the first time. Click **More info → Run anyway**.

---

## 🧮 How to Use

You provide four inputs:

| Input | Meaning |
|-------|---------|
| **Total resources** | Total number of instances of each resource type (one value per resource) |
| **Allocation** | Resources currently held by each process (matrix: processes × resources) |
| **Max claim** | Maximum resources each process may need in total (matrix) |
| **Pending Request** | Outstanding requests of each process (used for deadlock detection) |

The tool then calculates:

```
Available = Total − sum(Allocation)
Need      = Max − Allocation
```

Then use the buttons to **check the safe state**, **test a request**, or **detect deadlock**, and view the result in the graph panel.

### Data file format

Saved files are plain text, with one row per process and values separated by spaces. Example (the *Safe state* example):

```
Total:        10 10 10

Allocation:   0 1 0
              2 0 0
              3 0 2
              2 1 1
              0 0 2

Max:          7 5 3
              3 2 2
              9 0 2
              2 2 2
              4 3 3

Request:      0 0 0
              0 0 0
              0 0 0
              0 0 0
              0 0 0
```

> The exact on-disk layout is produced by the **Save…** button. The easiest way to create a valid file is to enter data in the GUI (or load a built-in example) and click **Save…**.

---

## 🧠 Algorithms

### Banker's Algorithm (Avoidance)
1. Compute `Available` and `Need`.
2. Find a process whose `Need ≤ Work`.
3. Assume it finishes and release its allocation: `Work += Allocation`.
4. Repeat. If every process can finish → **SAFE** (with the safe sequence); otherwise → **UNSAFE**.

For a request `Request_i`, the request is granted only if `Request_i ≤ Need_i`, `Request_i ≤ Available`, and the resulting state is still safe.

### Deadlock Detection
1. Use `Available` and the *pending request* matrix.
2. Repeatedly mark processes whose requests can be satisfied and release their resources.
3. Any unmarked processes are **deadlocked**. The tool also builds the **wait-for graph**, reports the **cycle**, and proposes victims for recovery.

---

## 🛠️ Run from Source (optional)

The application is written in Python 3 using only the standard library (Tkinter).

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
python app.py
```

### Build your own executable

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --icon myicon.ico --add-data "myicon.ico;." app.py
```

The executable will be created in the `dist/` folder.

---

## 📁 Project Structure

```
.
├── app.py            # Tkinter GUI (main entry point)
├── deadlock_core.py  # Core algorithms: safety check, request, detection, wait-for graph
├── myicon.ico        # Application icon
└── README.md
```
