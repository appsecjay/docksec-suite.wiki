# 🤝 Contributing to DockSec Suite

Thank you for considering contributing to **DockSec Suite**!

We welcome:

- Bug reports  
- Feature requests  
- Code contributions  
- Documentation improvements  
- Wiki updates  

---

## 🛠 Development Setup

Clone the repository:

```bash
git clone https://github.com/appsecjay/docksec-suite.git
cd docksec-suite
chmod +x docksec.sh

## ---
## ## Install required tools:
> > 1. * Docker
> > 1. * Trivy
> > 1. * Dockle
> > 1. * jq

---
## ✔ Code Style Rules
All shell scripts must pass ShellCheck (automatically checked by GitHub Actions).
Use set -euo pipefail in all Bash scripts.
Prefer portable POSIX-compliant shell syntax where possible.
Avoid pushing generated files (reports, logs, CSV, JSON).
## 🔀 Pull Request Process
Fork the repository
Create a new branch:
git checkout -b feature/your-feature
Commit your changes with descriptive messages
Push and open a Pull Request
Ensure all GitHub CI checks pass
Maintainer will review and merge
## 🗂 Repository Structure
docksec-suite/
│
├── docksec.sh                # main engine
├── images.sample.txt         # example
├── README.md
├── CONTRIBUTING.md           # this file
├── LICENSE
└── .github/workflows/        # CI pipelines
## 📬 Contact
For major issues or ideas, please open a GitHub issue.
Maintainer: Armors Security (Champa)

---

##  ✅ 5. BONUS: Auto-generated HTML Dashboard (optional but powerful)

Create this script:

**`generate_html.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail

CSV="reports/combined/docksec_all_images.csv"
OUT="reports/combined/docksec_report.html"

echo "[+] Generating HTML dashboard..."

{
  echo "<html><head>"
  echo "<title>DockSec Report</title>"
  echo "<style>"
  echo "table { border-collapse: collapse; width: 100%; font-family: Arial; }"
  echo "th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }"
  echo "th { background: #333; color: white; }"
  echo "</style>"
  echo "</head><body>"
  echo "<h1>DockSec Suite – Security Report</h1>"
  echo "<table>"

  # header
  IFS=',' read -r -a header < "$CSV"
  echo "<tr>"
  for col in "${header[@]}"; do echo "<th>$col</th>"; done
  echo "</tr>"

  tail -n +2 "$CSV" | while IFS=',' read -r -a row; do
    echo "<tr>"
    for col in "${row[@]}"; do echo "<td>$col</td>"; done
    echo "</tr>"
  done

  echo "</table></body></html>"
} > "$OUT"

echo "[+] HTML report saved to $OUT"
Make executable:
chmod +x generate_html.sh
Run:
./generate_html.sh