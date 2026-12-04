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

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `date`, `severity`, and `details` or the tool might fail. Running it is easy:

python loglens.py data/sample_logs.csv

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level error`. This will print results when the analysis is over. You can find the example data in the project somewhere.

## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
