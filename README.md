# Linux Server Health & Troubleshooting Toolkit

A set of Bash scripts to check and troubleshoot a Linux server, practised on AWS EC2 (Ubuntu).

## What is troubleshooting?

When something goes wrong on a server (a website is down, the server is slow, the disk is full), finding the real cause and fixing it is called troubleshooting.

## What is a toolkit?

A mechanic keeps tools in one bag. In the same way, this project keeps server check scripts and commands in one folder.

## Why this project?

Support engineers (Linux L1, NOC, Cloud Support) handle server alerts at any time of day. Scripts save them from typing many commands by hand and reduce mistakes.

## Modules

### Module 1: System Health Report (Completed)
- **Work:** Creates a report of disk, memory, CPU and top processes.
- **Use:** Gives a quick first look when a server is slow or hanging.
- **Commands:** `date`, `uptime`, `df -h`, `free -h`, `vmstat`, `ps`, `head`, `tee`
- **Details:** [module1-health.md](module1-health.md)

### Module 2: Log Analyzer (Planned)
- **Work:** Finds and counts ERROR and WARN lines in large and `.gz` log files.
- **Use:** Shows where and how often an error happened, without reading the whole log.
- **Commands:** `head`, `tail`, `less`, `grep`, `zcat`, `wc -l`

### Module 3: Process & Service Checker (Planned)
- **Work:** Checks whether services such as Nginx and SSH are running, stops a stuck process and tests the network.
- **Use:** Helps tell a network problem from a stopped service.
- **Commands:** `ps`, `kill`, `nohup`, `ip a`, `ping`, `systemctl status`

### Module 4: Backup & Cleanup Manager (Planned)
- **Work:** Backs up important files and logs, organises them and removes old temporary files.
- **Use:** Helps stop the disk from filling up and allows files to be restored.
- **Commands:** `mkdir`, `cp`, `mv`, `rm`, `rm -r`, `ls -l`

## Folder structure

```
linux-health-toolkit/
├── module1-health/
│   ├── health_check.sh
│   └── reports/
├── module2-logs/
├── module3-process/
├── module4-backup/
├── module1-health.md
└── README.md
```

## Author

Kumar Bhadkamkar - [GitHub](https://github.com/kumarbhadkamkar19-hash)
