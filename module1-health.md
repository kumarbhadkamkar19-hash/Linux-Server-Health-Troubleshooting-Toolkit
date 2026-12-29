# Module 1: System Health Report

A Bash script that shows the health of a Linux server in one report and saves it to a file.

## Files

| File | Purpose |
|---|---|
| `health_check.sh` | The script |
| `reports/` | Saved reports |

## Setup

```bash
mkdir -p ~/linux-health-toolkit/module1-health/reports
cd ~/linux-health-toolkit/module1-health
vi health_check.sh
```

In `vi`: press `i`, paste the script, press `Esc`, type `:wq` and press Enter.

## Script (`health_check.sh`)

```bash
#!/bin/bash
# Module 1: System Health Report
# Usage: bash health_check.sh | tee reports/health_$(date +%F).txt

echo "--- HEALTH REPORT ---"
date
uptime

echo "--- DISK ---"
df -h

echo "--- MEMORY ---"
free -h

echo "--- CPU ---"
vmstat 1 3

echo "--- TOP PROCESSES ---"
ps aux --sort=-%cpu | head -n 6
```

## Run

```bash
bash health_check.sh | tee reports/health_$(date +%F).txt
ls reports/
```

`tee` shows the report on screen and saves it at the same time. `$(date +%F)` adds today's date to the file name.

## What the script checks

| Command | Shows |
|---|---|
| `date` | Date and time of the report |
| `uptime` | How long the server has been running, and load average |
| `df -h` | Disk space |
| `free -h` | RAM and swap |
| `vmstat 1 3` | CPU and memory activity, 3 samples, 1 second apart |
| `ps aux --sort=-%cpu \| head -n 6` | Top 5 processes by CPU |

## Sample output (from AWS EC2)

```
---HEALTH REPORT---
Tue Dec 29 06:10:10 UTC 2026
 06:10:10 up  1:22,  2 users,  load average: 0.00, 0.00, 0.00
---DISK---
Filesystem       Size  Used Avail Use% Mounted on
/dev/root        6.7G  2.6G  4.1G  40% /
/dev/nvme0n1p13  989M  163M  759M  18% /boot
/dev/nvme0n1p15  105M  6.3M   99M   7% /boot/efi
---MEMORY--
               total        used        free      shared  buff/cache   available
Mem:           908Mi       305Mi       399Mi       2.7Mi       316Mi       603Mi
Swap:             0B          0B          0B
---CPU---
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 0  0      0 408700  22740 301292    0    0    61    10   99    0  0  0 100  0  0  0
 0  0      0 408656  22740 301296    0    0     0     0  193  108  0  0 100  0  0  0
 0  0      0 408656  22740 301296    0    0     0     0   57   50  0  0 100  0  0  0
---TOP PROCESSER---
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
ubuntu      1714  0.1  0.9  18936  8396 ?        S    05:17   0:04 sshd-session: ubuntu@pts/1
root           1  0.0  1.6  24784 15636 ?        Ss   04:47   0:01 /sbin/init
root        2097  0.0  0.0      0     0 ?        I    06:00   0:00 [kworker/0:1-events]
root           9  0.0  0.0      0     0 ?        I    04:47   0:00 [kworker/0:0-cgroup_offline]
ubuntu      1715  0.0  0.6   9516  5788 pts/1    Ss   05:17   0:00 -bash
```

*Temporary filesystems are left out of the disk section to keep it short.*

## Result of this run

- Disk `/` is 40% used.
- About 603 MiB of 908 MiB RAM is available.
- CPU is idle and load average is 0.00.
- No swap is configured.
