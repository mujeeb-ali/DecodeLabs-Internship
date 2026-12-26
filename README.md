<img src=".github/readme-banner.svg" width="100%" alt="DecodeLabs · Python, Tkinter, Cybersecurity">

# DecodeLabs · Cybersecurity internship

This repository collects my weekly cybersecurity exercises, project reports and a desktop checklist. The reports explain the assignments, while the Python files show the implementations.

## Try the checklist

Using fictional data, compare the findings for two different password lengths while keeping the other answers fixed. The score reflects the answers entered in the form.

```mermaid
flowchart LR
A[Form inputs] --> B[Checklist rules]
B --> C[Findings]
B --> D[Score]
C --> E[Results panel]
D --> E
```

## Project index

| Project | Materials |
| --- | --- |
| 01 · Password checker | [Python source](Week%2001/password-checker_p1.py) · [Report](Week%2001/Cyber_Security_Project_1_Report.pdf) |
| 02 · Text transformation | [Python source](Week%2002/plainToCipherText_p2.py) · [Report](Week%2002/Cyber_Security_Project_2_Report.pdf) |
| 03 · Phishing triage | [Triage toolkit](Week%2003/Phishing_Triage_Toolkit_DecodeLabs_p3.pdf) |
| 04 · System checklist | [Tkinter application](System_Vulnerability_Checklist_p4.py) |

## Open the checklist

Use Python 3 with Tkinter and a graphical desktop.


```sh
git clone https://github.com/mujeeb-ali/DecodeLabs-Internship.git
cd DecodeLabs-Internship
```

```sh
python -m tkinter
python System_Vulnerability_Checklist_p4.py
```

The first command opens a small test window. Close it to continue. The checklist displays findings and a score based on the responses you enter. Use fictional examples for the exercises and keep personal passwords out of the sample data.
