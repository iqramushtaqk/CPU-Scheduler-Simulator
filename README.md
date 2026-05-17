# CPU Scheduler Simulator

A Real-Time Interactive CPU Scheduling Simulator developed using Python and CustomTkinter.  
This project demonstrates multiple CPU scheduling algorithms with real-time visualization, adaptive feedback, and performance analysis.

---

## Features

- First Come First Serve (FCFS)
- Shortest Job First (SJF)
- Shortest Remaining Time First (SRTF)
- Priority Scheduling
- Round Robin Scheduling
- Multilevel Feedback Queue (MLFQ)
- Real-Time Gantt Chart Visualization
- Ready Queue Visualization
- Performance Metrics Calculation
- Dynamic Process Management
- Adaptive Scheduling Feedback
- GUI-Based Desktop Application

---

## Technologies Used

- Python
- Tkinter
- CustomTkinter
- PyInstaller
- Matplotlib

---

## Folder Structure

```text
CPU Scheduler Simulator/
│
├── algorithms.py              # Scheduling algorithms and logic
├── ui.py                      # GUI implementation
├── main.py                    # Application launcher
├── build_executable.bat       # Script to generate executable
├── requirements.txt           # Required Python libraries
├── README.md                  # Project documentation
├── main.spec                  # PyInstaller configuration
│
├── build/                     # Temporary build files
├── dist/                      # Final executable output
│   └── main.exe
│
└── __pycache__/               # Python cache files
```

---

## How to Run the Project

### Run Using Python

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python main.py
```

---

## Build Executable

Run:

```bash
build_executable.bat
```

The executable file will be created inside:

```text
dist/main.exe
```

---

## Performance Metrics

The simulator calculates:

- Average Waiting Time
- Average Turnaround Time
- CPU Utilization
- Throughput
- Response Time
- Process Completion Order

---

## GUI Features

- Live Gantt Chart
- CPU State Monitoring
- Ready Queue Visualization
- Real-Time Metrics Dashboard
- Adaptive Feedback Panel
- Dynamic Process Addition/Removal

---

## Course Information

**Course:** Operating Systems Lab  
**Semester Project:** Complex Computing Problem (CCP)  
**Institution:** Bahria University

---

## Executable File

The final executable application is available in:

```text
dist/main.exe
```

Users can run the application directly without installing Python.

---

## Group Members

- Iqra Mushtaq — 01-134241-018
- Rimsha Fareed — 01-134241-064