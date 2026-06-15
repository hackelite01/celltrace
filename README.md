# CellTrace CLI

Lightweight command-line utility for structured telecom-data workflows.

## Features

- Simple single-command execution
- Structured workflow logs in terminal output
- Output record generation in a configurable directory
- Optional seeded runs for repeatable behavior

## Requirements

- Python 3.10 or newer
- Windows 10/11 or Linux

## Setup

From the project directory:

```bash
python -m pip install -r requirements.txt
```

## Quick Start

```bash
python celltrace.cpython-314.pyc 1234567890
```

## Usage

```bash
python celltrace.cpython-314.pyc [OPTIONS] INDIAN_MOBILE
```

### Arguments

- `INDIAN_MOBILE`  
  10-digit mobile number.

### Options

- `--out DIR`  
  Output directory for generated files (default: `./dump`)
- `--seed N`  
  Optional integer seed for deterministic run patterns
- `--about`  
  Show tool/version information
- `--verbose`  
  Enable verbose CLI mode

## Examples

Default run:

```bash
python celltrace.cpython-314.pyc 1234567890
```

Custom output directory:

```bash
python celltrace.cpython-314.pyc --out ./dump 1234567890
```

Seeded run:

```bash
python celltrace.cpython-314.pyc --seed 42 1234567890
```

## Output

Each run provides:

- Request processing status
- Workflow stage progress
- Final result summary
- Record count details

Generated files are written to the configured output directory.

## Troubleshooting

### Python version error

Install Python 3.10 or newer and confirm:

```bash
python --version
```

### Missing dependencies

```bash
python -m pip install -r requirements.txt
```

### Command not found / file not found

- Make sure you are running the command from the project root.
- Ensure `celltrace.cpython-314.pyc` exists in the same folder.

---

**Version:** 1.5.0
