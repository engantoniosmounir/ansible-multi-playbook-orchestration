# 🚀 Ansible Multi-Playbook Orchestration Lab

## 📌 Overview

This project demonstrates how to orchestrate multiple Ansible playbooks into a single automated workflow using `import_playbook`.

In real-world DevOps environments, automation is modularized into separate playbooks for better maintainability, scalability, and clarity. This lab simulates that concept by combining service configuration and monitoring deployment into one execution flow.

---

## 🎯 Objectives

* Practice writing structured Ansible playbooks
* Learn how to orchestrate multiple playbooks
* Automate web server configuration
* Deploy a simple monitoring dashboard
* Handle real-world issues like port conflicts and broken repositories

---

## 🏗️ Project Structure

```
.
├── inventory.ini
├── main.yml
├── services.yml
├── monitoring.yml
├── metrics.sh
├── style.css
├── index.html
└── README.md
```

---

## ⚙️ Playbooks Breakdown

### 🔹 services.yml

Handles web server configuration:

* Stops conflicting services (Nginx & Apache2)
* Frees port 80 if occupied
* Removes broken repository files (Jenkins / Ansible PPA if needed)
* Updates system packages
* Installs Lighttpd web server
* Ensures Lighttpd is running and enabled on boot

---

### 🔹 monitoring.yml

Deploys a simple monitoring dashboard:

* Copies `metrics.sh` script
* Deploys frontend files (`index.html`, `style.css`)
* Executes script to generate system metrics
* Displays personalized output using user input

---

### 🔹 main.yml (Master Playbook)

```yaml
---
- import_playbook: services.yml
- import_playbook: monitoring.yml
```

This playbook orchestrates the full workflow by executing all playbooks in sequence.

---

## 🖥️ Inventory Configuration

```ini
[webservers]
localhost ansible_connection=local
```

---

## ▶️ How to Run

```bash
ansible-playbook -i inventory.ini main.yml --ask-become-pass
```

### أثناء التشغيل:

* سيُطلب منك إدخال كلمة مرور sudo
* ثم إدخال اسمك لاستخدامه داخل الـ dashboard

---

## ✅ Verification

Check Lighttpd service:

```bash
systemctl status lighttpd
```

Test locally:

```bash
curl http://localhost
```

Or open in browser:

```
http://localhost
```

---

## 🧠 Key Concepts Covered

* Ansible Playbooks
* Multi-Playbook Orchestration
* Service Management
* Package Installation (APT)
* Infrastructure Automation
* Troubleshooting (Ports & Repositories)
* Idempotency in Automation

---

## ⚠️ Troubleshooting

### مشكلة في `apt update`

قد تواجه أخطاء بسبب repositories مثل:

* Jenkins
* Ansible PPA

#### الحل:

```bash
sudo rm -f /etc/apt/sources.list.d/jenkins*
sudo rm -f /etc/apt/sources.list.d/ansible*
sudo apt clean
sudo apt update
```

---

## 💡 Real-World Insight

In production, infrastructure is rarely managed using a single playbook. Instead, DevOps engineers:

* Split tasks into reusable playbooks
* Use a master playbook to orchestrate workflows
* Ensure modular and scalable automation

This lab reflects that real-world practice.

---

## 👨‍💻 Author

**Antonios Mounir**
DevOps Engineer | Automation & Infrastructure Enthusiast

---

## ⭐ If you found this useful

Feel free to star the repo and share it 🚀
