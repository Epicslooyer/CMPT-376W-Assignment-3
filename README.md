# LogLens

LogLens is a local, command line Python Script for counting records in a CSV log file and the ability to filter by log level. Designed for undergraduate computing science students and new technical interns with basic terminal and CSV knowledge, LogLens reads your log file without modifying it and reports record counts. It does not diagnose system failures or repair log entries.

For detailed setup instructions, more usage examples, and troubleshooting refer to [LogLens installation guide](docs/INSTALL.md).

## Requirements

- **Python**: Version 3.10 or newer. Uses only standard Python library, no need for third party packages or `pip`.
- **Launcher**: Use `python`. Note that your system may use `python3` or `py`.

## Quick Start

1. Download or clone repository, extract files if necessary.
2. Open a terminal and navigate to the repository root directory containing `loglens.py`.
3. Run LogLens against [sample csv file](data/sample_logs.csv) to count `ERROR` count:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:
```text
Records matching ERROR: 2
```

4. Omit optional `--level` flag to count all records in the CSV:
```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:
```text
Records matching ALL: 6
```

Run `python loglens.py --help` from repository root to view all command line options.


## Input format

LogLens requires a valid CSV file with exact column headers and uppercase log levels:

- **Required headers:** `timestamp`, `level`, and `message`
- **Accepted `--level` values:** `INFO`, `WARN`, and `ERROR` (must be uppercase)
- **Arguments:** `--file` is required, and `--level` is optional

Refer to [sample CSV file](data/sample_logs.csv) for working example.

## Privacy and Support
- **Privacy:** LogLens runs entirely on your local machine. It does not transmit, upload, or store your CSV data to any external machines, and does not alter your input file.
- **Reporting issues:** Do not attach or post private or sensitive log files in public issues. Instead, share the exact command, error message returned, and a minimal sanitized CSV that reproduces your problem. 
