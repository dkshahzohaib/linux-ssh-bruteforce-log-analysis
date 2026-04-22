# 📁 Repo Name

```id="l9x3kq"
linux-ssh-bruteforce-log-analysis
```

---

# 📄 README.md (FULL READY VERSION)

## 🔐 Linux SSH Brute Force Log Analysis Lab

This repository demonstrates a hands-on **Security Operations Center (SOC) style investigation** of SSH authentication logs on a Linux system. The project simulates a **brute force attack** and analyzes system logs to detect and interpret suspicious login activity.

---

## 🎯 Objective

The goal of this lab is to:

* Understand Linux authentication logs
* Detect brute force SSH attacks
* Analyze failed login attempts
* Identify invalid users and suspicious activity
* Gain SOC-level log investigation skills

---

## 🧪 Environment

* Linux (Kali Linux)
* SSH Service (OpenSSH)
* Logging system: `journalctl`

---

## 🚨 Attack Simulation

A brute force attack was simulated using repeated SSH login attempts with invalid usernames and incorrect passwords:

```bash id="f4p2mz"
ssh fakeuser@localhost
ssh admin@localhost
```

Multiple failed authentication attempts were generated to create realistic log data.

---

## 🔍 Log Analysis

### 1. View SSH service logs

```bash id="p3n6wq"
sudo journalctl -u ssh --since "10 minutes ago"
```

---

### 2. Detect failed login attempts

```bash id="k8q0fd"
sudo journalctl -u ssh | grep -i "failed"
```

---

### 3. Identify invalid users

```bash id="v7m1lx"
sudo journalctl -u ssh | grep -i "invalid user"
```

---

### 4. Count brute force attempts by IP

```bash id="b2x9rj"
sudo journalctl -u ssh | grep -i "failed" | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr
```

---

### 5. Check authentication system response

```bash id="z6k4dp"
sudo journalctl -u ssh | grep -i "pam_unix"
```

---

## 📊 Findings

* Multiple failed SSH login attempts were detected
* Invalid usernames were used during authentication attempts
* PAM (Pluggable Authentication Module) system blocked repeated failures
* SSH session was automatically terminated after multiple failed attempts
* No successful authentication was observed

---

## 🧠 Conclusion

This investigation confirms a **simulated brute force SSH attack** on the system. The Linux authentication system successfully detected and blocked unauthorized access attempts. This exercise demonstrates key SOC skills including log analysis, threat detection, and system monitoring.

---

## 📁 Project Structure

```id="xq4v2b"
linux-ssh-bruteforce-log-analysis/
│
├── README.md
├── commands.sh
└── screenshots/
    └── ssh-logs.png
```

---

## 💡 Skills Demonstrated

* Linux log analysis (`journalctl`)
* SSH security monitoring
* Brute force attack detection
* SOC investigation workflow
* Incident-style reporting

---

## 🚀 Future Improvements

* Add Splunk version of same attack detection
* Automate brute force detection alerts
* Map logs to MITRE ATT&CK framework
* Add dashboard visualization

---

## 📌 Author

Cybersecurity learner building hands-on SOC skills through real log analysis and attack simulations.

---

# 📄 commands.sh (ADD THIS FILE)

```bash id="g5n7xw"
# View SSH logs
sudo journalctl -u ssh

# Failed login attempts
sudo journalctl -u ssh | grep -i "failed"

# Invalid users
sudo journalctl -u ssh | grep -i "invalid"

# Count attacks by IP
sudo journalctl -u ssh | grep -i "failed" | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr

# PAM authentication logs
sudo journalctl -u ssh | grep -i "pam_unix"
```

---

# 🚀 Git Commands (UPLOAD TO GITHUB)

```bash id="q1m8wp"
git init
git add .
git commit -m "Linux SSH brute force log analysis SOC lab"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/linux-ssh-bruteforce-log-analysis.git
git push -u origin main
```

---

# 🔥 What this repo proves

Recruiters will see:

✔ Real log investigation
✔ Brute force detection
✔ Linux SOC skills
✔ Incident-style thinking
✔ Hands-on cybersecurity ability
