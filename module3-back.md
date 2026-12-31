# Module 3: Backup & Cleanup Manager

A Bash script that backs up important files, checks the copy and removes a temporary file.

## Files

| Item | Purpose |
|---|---|
| `backup_cleanup.sh` | The script |
| `data/` | Practice files: `app.log`, `app.conf`, `temp.tmp` |
| `backup/` | One folder per run, named with date and time |
| `report/` | Saved reports |

## Setup

```bash
cd ~/linux-health-toolkit
mkdir -p module3-back/{backup,data,report}
cd module3-back
echo "application" > data/app.log
echo "port=8080" > data/app.conf
echo "temporary" > data/temp.tmp
vi backup_cleanup.sh
```

## Script (`backup_cleanup.sh`)

```bash
echo "===== BACKUP REPORT ====="
date

folder="backup/b_$(date +%F_%H%M%S)"

mkdir -p "$folder"

cp data/app.log data/app.conf "$folder"

diff data/app.log "$folder/app.log" &&
diff data/app.conf "$folder/app.conf" &&
echo "Backup OK"

rm -iv data/temp.tmp
```

## Run

```bash
bash backup_cleanup.sh | tee report/report_$(date +%F).txt
```

## Output

```
===== BACKUP REPORT =====
Thu Dec 31 12:36:41 UTC 2026
Backup OK
rm: remove regular file 'data/temp.tmp'? y
removed 'data/temp.tmp'
```

## How it works

| Command | Use |
|---|---|
| `mkdir -p` | Creates the backup folder |
| `cp` | Copies the files into it |
| `diff` | Compares original and copy; prints nothing if they match |
| `&&` | Runs the next command only if the previous one succeeded |
| `rm -iv` | Asks before deleting and shows what was removed |

## Restore test

```bash
latest=$(ls -dt backup/b_* | head -n 1)
rm data/app.log
cp "$latest/app.log" data/
cat data/app.log     # output: application
```
