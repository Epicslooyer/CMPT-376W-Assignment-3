# LogLens

LogLens is a local, command line Python Script for counting records in a CSV log file and the ability to filter by log level. Designed for ungraduate computing science students and new technical interns with basic terminal and CSV knowledge, LogLens reads your log files without modifying it and reports record counts. It does not diagnose system failures or repair log entries.

## Requirements

- **Python**: Version 3.10 or newer. Uses only standard Python library, no need for third party packages or `pip`.
- **Launcher**: Use `python`, though your system may use `python3` or `py`.

## Quick Start

1. Download or clone repository, extract files if necessary.
2. Open a terminal and navigate to the repository root directory containing `loglens.py`.
3. Run LogLens against [sample csv file](data/sample_logs.csv) to count `Error` count:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:
```Plaintext
Records matching Error: 2
```

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
