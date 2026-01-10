# python-server-log-analyzer
A Python CLI tool that automates server log analysis using Regex to detect critical error patterns and aggregate failure metrics.
# Automated Server Log Analysis Tool

## 📌 Project Overview
A Python-based CLI tool designed to automate the parsing of raw server logs. It identifies critical error patterns (HTTP 404/500) and aggregates traffic metrics to help support engineers quickly root-cause application issues.

## 🚀 Features
* **Regex Pattern Matching:** Efficiently extracts IP addresses and HTTP status codes from unstructured text.
* **Automated Reporting:** Generates a readable summary of server health and top active users.
* **Error Handling:** Robust file handling to prevent crashes on missing or corrupt log files.

## 📸 Implementation

### 1. Core Logic (Regex & Parsing)
Using the `re` and `collections` modules to parse data efficiently.
![Code Logic](screenshots/01-code-logic.png)

### 2. Execution & Output
Running the script against sample Apache logs to generate a health report.
![Terminal Output](screenshots/02-terminal-execution.png)

## 💻 Usage
```bash
# Clone the repository
git clone [https://github.com/yourusername/python-server-log-analyzer.git](https://github.com/yourusername/python-server-log-analyzer.git)](https://github.com/ST10303347vc/python-server-log-analyzer.git)

# Run the analyzer
python log_parser.py
