# 🕵️‍♂️ VulnScanX

**VulnScanX** is a lightweight Python-based vulnerability scanner that detects open TCP ports, identifies running services, and exports clean reports in **JSON**, **HTML**, and **PDF** formats.

---

## 🚀 Features
- 🔍 Fast and simple TCP port scanning  
- 📄 Export results as JSON, HTML, and PDF  
- 💻 CLI-based workflow for security professionals  
- ⚙️ Modular and extendable architecture  
- 🧩 Built using `nmap`, `jinja2`, and `weasyprint`

---

## 📦 Installation

```bash
git clone https://github.com/Akshatraja/Same-Vulnscanx
cd vulnscanx
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
🧪 Usage
bash
Copy code
# Run a simple localhost scan
python -m vulnscanx.cli scan --target 127.0.0.1 --ports 22,80 --out report.json --export-html --export-pdf
Then open report.html or report.pdf for a full summary.

🧰 Example Output
report.json → structured data

report.html → browser-friendly dashboard

report.pdf → printable version of the report

⚠️ Disclaimer
This tool is for educational and authorized security testing only.
Unauthorized scanning of networks is illegal.
