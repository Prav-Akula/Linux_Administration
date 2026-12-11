### Day 4/7: Linux Administration- Process Management and Troubleshooting


Process management involves monitoring and controlling running processes, while troubleshooting helps identify and resolve issues affecting system performance.


Let's understand it through an example.



### Scenario:

Users report that an application hosted on an AWS EC2 instance is responding slowly. You suspect that one or more processes are consuming excessive CPU or memory.

### 1. Check system load.

    uptime

* Displays system load averages and helps identify whether the server is under heavy load.



### 2. Monitor CPU and memory usage.

    top 

* Displays running processes, CPU utilization, memory consumption, and system activity in    real time.



### 3. Identify processes consuming the most CPU.

    ps aux --sort=-%cpu | head

* Lists the top processes sorted by CPU usage.



### 4. Identify processes consuming the most memory.

    ps aux --sort=-%mem | head

* Lists the top processes sorted by memory usage.



### 5. Investigate a specific process.

    ps -p <PID> -o pid,ppid,user,%cpu,%mem,cmd 

* Displays details about a process using its Process ID (PID).



### 6. Check available memory.

    free -h

* Displays total, used, and available memory and swap usage.



### 7. Stop an unresponsive process (if necessary).

    kill <PID>

* Sends a termination signal to the process. Use this only after identifying the process   and confirming it is safe to stop.



### Foreground vs. Background Processes

Foreground process: Runs directly in the terminal and occupies the shell until it completes. Example: top

Background process: Runs without keeping the terminal occupied, allowing you to execute other commands. Example: sleep 300 &



### Key takeaway:

As a DevOps engineer, monitoring CPU and memory consumption helps identify resource-intensive processes, investigate performance bottlenecks, and maintain application stability.

