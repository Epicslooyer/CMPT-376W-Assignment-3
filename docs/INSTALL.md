# Install and run LogLens

This installation guide explains how to set up and run LogLens from the command line. It is intended for undergraduate computing students and new technical interns who are familiar with basic CSV files and navigating terminals.

For a higher level overview of LogLens, refer to [LogLens project overview](../README.md)

## Requirements

- **Python:** Version `3.10` or newer
- **Dependencies:** None (LogLens only uses standard Python library, do not run `pip install`)
- **Network access:** Not required (LogLens runs locally and never uploads or modifies your files)
- **Launcher:** Examples below use `python`. Note that your local machine may use `python3` or `py`

## Getting the program

LogLens does not require a package installation. To set up the project locally:

1. Get the repository files by cloning the repository or downloading and extracting the files.
2. Open a terminal and change to the **repository root**, the top-level directory containing `loglens.py`.
3. Confirm your location by checking that `loglens.py` and `data/` directory are visible in the current working directory. 

## Run LogLens 

All commands must be run from the repository root. The `--file` argument is required and `--level` is optional. 

### 1. Count records matching a specific log level 

Run LogLens on the [sample CSV file](../data/sample_logs.csv) filtered by `ERROR`:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```PlainText
Records matching ERROR: 2
```

### 2. Count all records in a file

Get rid of `--level` to count every record in the CSV not dependent of level:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

### 3. Run LogLens on your own CSV file

Replace `<path/to/your_log.csv>` with the path to your own CSV file, can be relative or full path:

```bash
python loglens.py --file <path/to/your_log.csv> --level WARN
```

To view all supported command-line flags, run:

```bash
python loglens.py --help
```

## CSV format 

Before running LogLens on your own log data, check that your CSV meets these requirements:

- **Column headers:** The first row must contain `timestamp`, `level`, and `message` (exact spelling and lowercase).
- **Accepted log levels:** Values passed to `--level` must be either `INFO`, `WARN`, or `ERROR` exactly in uppercase.
- **File safety:** LogLens only reads the input file and does not edit, repair, or overwrite your CSV.

For reference example of valid formatting, refer to [sample CSV file](../data/sample_logs.csv)

## Troubleshooting

- **Missing file or path error**: Confirm the path in `--file` exists and that your terminal is in the repository root (the directory with `loglens.py`).
- **CSV format or header error**: Check the CSV includes the exact headers `timestamp`, `level`, and `message` and that any `--level` flag uses uppercase `INFO`, `WARN`, or `ERROR`.
- **Unrecognized `python` command:** Try running same command with `python3` or `py`, also confirm that your installed Python version is `3.10` or newer.

## Reporting an issue

If you encounter an unresolved issue and need to report it:
- **Do not:** Attach or paste private or sensitive CSV log files into a public issue.
- **Do:** Include the exact command you ran, full error message returned, and a minimal sanitized CSV example that reproduces the problem. 
