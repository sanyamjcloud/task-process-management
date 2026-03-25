# Linux Process Management Commands

## Overview

This repository demonstrates essential Linux process management techniques used to monitor, control, and troubleshoot running applications. It focuses on practical command-line usage for real-world system administration.

## Objectives

* Monitor system processes
* Manage running applications
* Control resource utilization
* Troubleshoot system performance issues

## Environment

* OS: Linux (Ubuntu)
* Tools: ps, top, htop, kill, nice, renice

## Key Commands and Usage

### 1. Viewing Running Processes

List all active processes:

```bash
ps aux
```

Real-time process monitoring:

```bash
top
```

Enhanced interactive monitoring (if installed):

```bash
htop
```

---

### 2. Filtering Processes

Search for a specific process:

```bash
ps aux | grep <process_name>
```

---

### 3. Terminating Processes

Kill a process using PID:

```bash
kill <PID>
```

Force kill a process:

```bash
kill -9 <PID>
```

Kill by process name:

```bash
pkill <process_name>
```

---

### 4. Process Priority Management

Start a process with priority:

```bash
nice -n 10 <command>
```

Change priority of running process:

```bash
renice 10 -p <PID>
```

---

## Project Structure

```bash
commands.txt
notes.txt
```

## How to Use

1. Clone Repository

```bash
git clone <repo-url>
cd linux-process-management-commands
```

2. Execute commands directly in terminal as documented

## Sample Output

**Process List Example:**

```bash
USER       PID %CPU %MEM COMMAND
ubuntu    1234  5.0  1.2 python app.py
```

(Add actual terminal screenshots here)

## Key Concepts Covered

* Process lifecycle management
* CPU and memory monitoring
* Process termination and control
* Priority scheduling

## Real-World Use Cases

* Debugging high CPU usage
* Killing unresponsive applications
* Monitoring production servers
* Managing background services

## Possible Enhancements

* Add script for automated process monitoring
* Integrate alerts for high resource usage
* Combine with logging tools

## Conclusion

This repository provides hands-on exposure to Linux process management, enabling effective monitoring and control of system resources in real-world environments.
