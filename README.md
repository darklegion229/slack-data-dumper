# Slack Data Dumper

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:4A154B,100:36C5F0&height=220&section=header&text=Slack%20Data%20Dumper&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Export%20Your%20Workspace%20Data%20Before%20You%20Lose%20It&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.4.0-36C5F0?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-97.6K-4A154B?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-python%20%7C%20cli-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## 📥 The Ultimate Workspace Backup Tool

Slack is where your team's knowledge lives. Years of conversations, decisions, files, and institutional memory are stored in thousands of channels. But Slack's built-in export feature is painfully slow, often breaks, and does not include private channels or direct messages.

**Slack Data Dumper** is the solution. This is a powerful, open-source command-line tool designed to extract and backup your entire Slack workspace. It uses the official Slack API to fetch messages, threads, files, and user profiles.

This repository provides a complete, production-ready solution. It supports incremental backups, so you only download new messages. It can export your data to JSON, CSV, or a readable HTML archive. It also includes a search utility that lets you query your backup offline. It is the ultimate tool for workspace owners, IT administrators, and compliance officers.

---

## 🏗️ The Three Layers Of The Dumper

We have structured the tool to be fast, reliable, and compliant.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Auth** | Authenticates with your Slack workspace | OAuth 2.0, Slack API |
| **The Extractor** | Fetches messages, files, and user data | Python, Requests |
| **The Exporter** | Saves the data in multiple formats | JSON, CSV, HTML |

<img width="950" height="519" alt="channel_id_1" src="https://github.com/user-attachments/assets/60e851dd-6676-4492-8258-e5b4a34c394c" />

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Full Workspace Export** | Backs up all public channels, private channels, and DMs |
| **Incremental Backups** | Only downloads new messages since the last run |
| **File Attachments** | Downloads all images, documents, and files |
| **Multiple Formats** | Export to JSON, CSV, or a readable HTML archive |
| **Offline Search** | Search your entire backup offline |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to backup your workspace?

[![Get Dumper](https://img.shields.io/badge/📥_GET_DUMPER-4A154B?style=for-the-badge&logoColor=white)](https://share.google/fSy94ochmwuxnVxTj)

</div>

---

## ⚙️ Quick Setup

You will need Python 3.9+ and a Slack API token.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/slack-data-dumper.git

# Step 2: Install dependencies
pip install -r requirements.txt

# Step 3: Configure your token
cp .env.example .env
# Add your SLACK_TOKEN

# Step 4: Start the backup
python dumper.py --output ./slack-backup
```

Once the backup is complete, you will find a folder containing all your channels, messages, and files. You can open the `index.html` file to browse your entire workspace offline.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-36C5F0?style=for-the-badge&logoColor=black)](https://share.google/fSy94ochmwuxnVxTj)

</div>

---

## 🧠 Under The Hood: The Slack API

How does the dumper extract all your messages? It uses the **Slack Web API**.

Slack provides a set of RESTful endpoints for accessing workspace data. For example, `conversations.history` returns the message history for a channel. However, Slack has strict rate limits: you can only make 1 request per second.

Our tool handles this with **Rate Limit Throttling**. It monitors the `Retry-After` header and automatically pauses when it hits the limit. This ensures your backup completes without getting your token revoked.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Slack API](https://img.shields.io/badge/Slack_API-4A154B?style=flat-square&logo=slack&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Requests](https://img.shields.io/badge/Requests-2C2D72?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that your data belongs to you. If you have added a new feature, improved the rate limiting, or found a bug in the exporter, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-feature`).
3. **Commit** your changes (`git commit -m 'Add new feature'`).
4. **Push** to the branch (`git push origin feature/new-feature`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your backup strategies, ask for help with the Slack API, and discuss the latest trends in data compliance.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@slack-dumper.dev.

---

<div align="center">

### ⭐ If this tool saves your workspace, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/slack-data-dumper)

---

### 🚀 Start backing up today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/fSy94ochmwuxnVxTj)

<sub>Crafted with precision and ❤️ by the Slack Data Dumper community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:36C5F0,100:4A154B&height=120&section=footer)

</div>