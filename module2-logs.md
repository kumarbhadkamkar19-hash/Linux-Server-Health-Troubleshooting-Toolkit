# Module 2: Log Analyzer

A Bash script that counts and shows the ERROR and WARN lines in a log file.

## Files

| File | Purpose |
|---|---|
| `log_analyzer.sh` | The script |
| `sample_logs/app.log` | Practice log file |
| `reports/` | Saved reports |

## Setup

```bash
cd ~/linux-health-toolkit
mkdir -p module2-logs/sample_logs module2-logs/reports
cd module2-logs
vi sample_logs/app.log
vi log_analyzer.sh
```

## Sample log

```
INFO Application started
INFO User login successful
WARN High memory usage
ERROR Database connection failed
INFO Retry connection
ERROR Database timeout
WARN Response time slow
INFO Application running
ERROR API request failed
INFO Request completed
```

## Script (`log_analyzer.sh`)

```bash
#!/bin/bash
# Module 2: Log Analyzer
LOG="sample_logs/app.log"

echo "===== LOG ANALYZER ====="
echo
echo "TOTAL LINES:"
wc -l < "$LOG"
echo
echo "ERROR COUNT:"
grep -c "ERROR" "$LOG"
echo
echo "WARN COUNT:"
grep -c "WARN" "$LOG"
echo
echo "ERROR DETAILS:"
grep -n "ERROR" "$LOG"
echo
echo "WARN DETAILS:"
grep -n "WARN" "$LOG"
echo
echo "LATEST LOGS:"
tail -n 5 "$LOG"
```

## Run

```bash
bash log_analyzer.sh | tee reports/log_report_$(date +%F).txt
```

## Output

```
===== LOG ANALYZER =====

TOTAL LINES:
10

ERROR COUNT:
3

WARN COUNT:
2

ERROR DETAILS:
4:ERROR Database connection failed
6:ERROR Database timeout
9:ERROR API request failed

WARN DETAILS:
3:WARN High memory usage
7:WARN Response time slow

LATEST LOGS:
ERROR Database timeout
WARN Response time slow
INFO Application running
ERROR API request failed
INFO Request completed
```

## Commands practised

| Command | Use |
|---|---|
| `wc -l sample_logs/app.log` | Count lines |
| `head -n 3 sample_logs/app.log` | First 3 lines |
| `tail -n 3 sample_logs/app.log` | Last 3 lines |
| `less sample_logs/app.log` | Read page by page (`q` to quit) |
| `grep -i "error" sample_logs/app.log` | Search, ignoring upper or lower case |
| `gzip -k sample_logs/app.log` | Compress and keep the original |
| `zcat sample_logs/app.log.gz \| wc -l` | Count lines in a compressed log |
| `zcat sample_logs/app.log.gz \| grep -c "ERROR"` | Count errors in a compressed log |
