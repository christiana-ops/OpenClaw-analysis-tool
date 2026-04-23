# OpenClaw Security Scanner

This tool performs lightweight static analysis of the OpenClaw repository to identify potential security-relevant patterns.

## Features
- Scans files for authentication, API, remote execution, file access, and key management patterns
- Outputs categorized findings
- Supports TXT and CSV reports

## Usage
python scan_openclaw.py <path_to_repo>

## Purpose
Supports security analysis by identifying areas related to attack surface and potential vulnerabilities.

## Limitation
Findings are heuristic and do not prove exploitability.
