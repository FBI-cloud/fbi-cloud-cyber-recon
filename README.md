# fbi-cloud-cyber-recon
A hands-on cybersecurity reconnaissance lab by FBI-Cloud, designed to explore early-stage penetration testing techniques such as network scanning, domain intelligence gathering, and system foot printing.





FBI-Cloud Recon Lab

Overview
FBI-Cloud Recon Lab is a beginner-friendly cybersecurity reconnaissance toolkit designed to demonstrate foundational techniques used in ethical hacking and penetration testing.

This project focuses on **information gathering (reconnaissance)**, which is the first and most critical phase in any security assessment.

It simulates real-world attacker methodology in a controlled and educational environment.


 Objectives
- Understand how attackers collect target information
- Practice basic network and web reconnaissance techniques
- Learn OSINT (Open Source Intelligence) fundamentals
- Build hands-on cybersecurity scripting skills using Python



Features
 Domain WHOIS lookup
 IP and port scanning (basic)
 HTTP header analysis
 Simple network footprinting
 Output results for analysis



Tools & Technologies
- Python 3
- socket library
- requests library
- python-whois
- subprocess



Project Structure

FBI-Cloud-Recon-Lab/ │ ├── scanner.py ├── whois_lookup.py ├── header_checker.py ├── requirements.txt └── notes/ └── recon_methods.md



 How to Use

 1. Clone the repository
```bash
git clone https://github.com/FBI-Cloud/fbi-cloud-recon-lab.git
cd fbi-cloud-recon-lab

2. Install dependencies

pip install -r requirements.txt

3. Run a script

python scanner.py


---

⚠️ Disclaimer

This project is for educational purposes only.
Do not use it on systems or networks you do not own or have permission to test.


---

👤 Author

FBI-Cloud
Cybersecurity Enthusiast | Penetration Testing Learner
Focused on offensive security, vulnerability research, and real-world cybersecurity practice.




📌 Future Improvements

Advanced port scanning (multi-threaded)

Subdomain enumeration

Vulnerability detection module

GUI dashboard for recon results


