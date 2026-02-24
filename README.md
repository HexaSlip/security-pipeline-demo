# Security Pipeline Demo

This project demonstrates a simple DevSecOps workflow using GitHub Actions and Bandit to automate security scanning in a Python repository.

## 🔍 What This Pipeline Does
- Runs automatically on every **push** and **pull request**
- Sets up a Python environment on a GitHub Actions runner
- Installs and executes **Bandit**, a static analysis tool for Python
- Scans the repository for insecure code patterns
- Generates a **JSON security report**
- Uploads the report as a downloadable workflow artifact

## 🛠️ Why I Built This
I created this project to gain hands-on experience with:
- CI/CD automation
- Static analysis tools
- Security scanning in development pipelines
- GitHub Actions workflow configuration
- Understanding how DevSecOps teams integrate automated security checks into engineering workflows

- This project helped me build intuition around how automated security controls fit into real-world development processes.

- ## 📁 Files in This Repository
- - `app.py` - A simple Python file used as a baseline for scanning
  - `.github/workflows/security-scan.yml` - The GitHub Actions workflow that runs Bandit
  - `bandit-report.json` - Generated automatically during workflow runs (available as an artifact)

 ## 📄 Example Output

 A successful run produces:
 - A green checkmark in GitHub Actions
 - A downloadable `bandit-report.json` artifact
 - A summary of any detected issues ( or an empty result if the code is clean)



## 🧪 How to Reproduce This Pipeline

Follow these steps to recreate the same GitHub Actions security workflow in your own repository:
### 1. Create a New Repository

- Go to GitHub and create a new public repository.
- Add at least one Python file (e.g., `app.py`) so Bandit has something to scan.
  
### 2. Add the GitHub Actions Workflow

Create the following file in your repository:

.github/workflows/security-scan.yml

Paste this workflow configuration:

```yaml
name: Security Scan

on:
  push:
  pull_request:

jobs:
  bandit-scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install Bandit
        run: pip install bandit

      - name: Run Bandit Security Scan
        run: bandit -r . -f json -o bandit-report.json

      - name: Upload Bandit Report
        uses: actions/upload-artifact@v4
        with:
          name: bandit-report
          path: bandit-report.json
```
### 3. Commit and Push
Once the workflow file is committed:
* GitHub Actions will automatically trigger a run.
* You can view progress under the **Actions** tab.

### 4. Download the Security Report
After the workflow completes:
* Open the latest run in the **Actions** tab.
* Scroll to **Artifacts**.
* Download the ``bandit-report`` JSON file to review the scan results.

### 5. Modify and Experiment
Try adding:
* More Python files
* Intentional insecure patterns
* Additional security tools
This helps you see how Bandit behaves and how automated security checks fit into a DevSecOps workflow.
 
# 🚀 Next Steps

 Future improvements could include:
 - Adding more Python files to expand scan coverage
 - Integrating additional security tools (e.g., Semgrep, CodeQL)
 - Adding notifications or PR comments for detected issues
