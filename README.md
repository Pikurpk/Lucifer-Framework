<div align="center">

```text
      / _/ ____/ | ____
     / \ ___ / _ _ __ \ __/ __
    \ _\ ( <> ) | /| | \ /
     _ /_/|| || _ >
         / /

██╗     ██╗   ██╗ ██████╗██╗███████╗███████╗██████╗ 
██║     ██║   ██║██╔════╝██║██╔════╝██╔════╝██╔══██╗
██║     ██║   ██║██║     ██║█████╗  █████╗  ██████╔╝
██║     ██║   ██║██║     ██║██╔══╝  ██╔══╝  ██╔══██╗
███████╗╚██████╔╝╚██████╗██║██║     ███████╗██║  ██║
╚══════╝ ╚═════╝  ╚═════╝╚═╝╚═╝     ╚══════╝╚═╝  ╚═╝
```

# ⚡ LUCIFER v3.0 - Mobile & Desktop Penetration Testing Framework

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Linux%20%7C%20Windows-success?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**LUCIFER** is a powerful, all-in-one Python-based CLI penetration testing and security assessment framework. Designed for security researchers, penetration testers, and ethical hackers to perform reconnaissance, web vulnerability scanning, network auditing, and payload generation seamlessly on both mobile (Termux) and desktop environments.

</div>

---

## ⚠️ Legal Disclaimer

> **This tool is strictly for Educational and Authorized Security Testing purposes only.**  
> Using this tool against targets without prior mutual consent is **illegal**. It is the end user's responsibility to obey all applicable local, state, and federal laws. The developer assumes no liability and is not responsible for any misuse or damage caused by this program.

---

## 🚀 Key Features

| Module | Capabilities |
| :--- | :--- |
| 🔍 **Reconnaissance** | DNS Enumeration, Subdomain Bruteforce, Port Scanning (Nmap + Python fallback), Directory Bruteforce |
| 🌐 **Web Attacks** | SQL Injection (SQLi), Cross-Site Scripting (XSS), LFI, Command Injection Detection, Security Header Analysis |
| 💉 **Payload Generator** | Reverse Shells (`Python`, `PHP`, `Bash`, `Perl`, `Ruby`, `Netcat`), Windows PowerShell, Web Shells |
| 🎧 **Listener** | Netcat Listener, Python Multi-Client Handler, Built-in HTTP/HTTPS Servers |
| 💥 **Exploitation** | Privilege Escalation Checker, Credential Dumper, Hydra Bruteforce Integration |
| 📡 **Network Attacks** | ARP Scan, Ping Sweep, Slowloris DoS Testing, MAC Address Changer *(requires root)* |
| 🎣 **Phishing Kit** | Built-in credential capture & awareness testing templates (Facebook, Google, etc.) |

---

## 🛠️ Installation & Setup

### 📱 Termux (Android)
```bash
pkg update && pkg upgrade -y
pkg install python git -y
git clone https://github.com/YOUR_USERNAME/Lucifer-Framework.git
cd Lucifer-Framework
pip install -r requirements.txt
python lucifer.py
```

### 🐧 Linux (Debian / Ubuntu / Kali)
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3 python3-pip git -y
git clone https://github.com/YOUR_USERNAME/Lucifer-Framework.git
cd Lucifer-Framework
pip3 install -r requirements.txt
python3 lucifer.py
```

### 🪟 Windows (via WSL or Command Prompt)
> *Note: Make sure **Python 3.8+** is installed and added to PATH.*
```bash
git clone https://github.com/YOUR_USERNAME/Lucifer-Framework.git
cd Lucifer-Framework
pip install -r requirements.txt
python lucifer.py
```

---

## 📸 Screenshots

<div align="center">
  <!-- Add your terminal screenshot link below -->
  <img src="https://via.placeholder.com/800x400?text=LUCIFER+v3.0+Terminal+Interface" alt="LUCIFER Banner & Menu" width="80%"/>
</div>

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/YOUR_USERNAME/Lucifer-Framework/issues).

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 🧑‍💻 Author

* **Your Name** – *Initial Work & Maintenance* – [@YOUR_USERNAME](https://facebook.com/pk.the.lucifer)

---

## 📜 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
