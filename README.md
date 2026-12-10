# 💬 PrivateChat

### Lightweight, Self-Hosted & Customizable Chat Application

[![Version](https://img.shields.io/badge/Version-v3.0.2-blue?style=for-the-badge)](https://github.com/trippleskill/PrivateChat/releases/tag/v3.0.2)
![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Self Hosted](https://img.shields.io/badge/Self--Hosted-Yes-success?style=for-the-badge)

A lightweight, self-hosted chat application built with PHP, MySQL and JavaScript. Create your own chat rooms, communicate with friends and share files directly on your own server.

No Composer, npm, external CDN or complicated setup required.

---

## 📥 Download

[![Download](https://img.shields.io/badge/Download-v3.0.2-2EA44F?style=for-the-badge&logo=github)](https://github.com/trippleskill/PrivateChat/releases/tag/v3.0.2)

Download the latest ZIP package from the GitHub Releases page.

---

## ✨ Features

- 💬 Multi-user messaging
- 🏠 Public and custom chat rooms
- 🟢 Online user status
- 😎 12 profile moods
- ↩️ Message replies
- ❤️ Message likes
- ✏️ Edit and delete messages
- 📋 Copy messages
- 📁 File sharing up to 100 MiB
- 🖼️ Image, video and audio support
- 📄 PDF and TXT file support
- 🎨 5 customizable themes
- 🌍 4 supported languages
- 🔑 Optional password protection
- 🛡️ CSRF protection
- ⚡ Incremental message updates
- 🖥️ Easy web-based installation
- 📦 No external dependencies

---

## 🎨 Available Themes

| Theme | Style |
| --- | --- |
| General | Default |
| Kitty | Custom theme |
| Moon | Custom theme |
| Orca | Custom theme |
| Code | Custom theme |

---

## 🌍 Supported Languages

| Language | Status |
| --- | --- |
| 🇬🇧 English | ✅ Supported |
| 🇮🇷 Persian | ✅ Supported |
| 🇸🇦 Arabic | ✅ Supported |
| 🇷🇺 Russian | ✅ Supported |

---

## ⚙️ Requirements

Before installing PrivateChat, make sure your server supports:

- PHP 8.1 or higher
- MySQL or MariaDB
- PDO MySQL extension
- MBString extension
- Fileinfo extension
- PHP-compatible web hosting
- Apache with .htaccess support (recommended)
- HTTPS (recommended)

---

## 🚀 Installation

### Step 1 — Download

Download the latest release:

https://github.com/trippleskill/PrivateChat/releases/tag/v3.0.2

### Step 2 — Upload

Extract the ZIP file and upload all project files, including hidden files, to your web hosting directory.

### Step 3 — Database

Create a new MySQL or MariaDB database and a database user with the required permissions.

### Step 4 — Setup

Restrict public access during installation.

Open the installer in your browser:

```text
https://your-domain.com/setup.php
```

Enter your database information and configure your chat application.

### Step 5 — Start Chatting

Once installation is complete, open:

```text
https://your-domain.com/
```

Your PrivateChat installation is ready!

---

## 📂 Project Structure

```text
PrivateChat/
├── .github/
├── assets/
├── dev/
├── js/
├── tests/
├── uploads/
├── .htaccess
├── .gitignore
├── .user.ini
├── chat_api.php
├── config.php
├── config.example.php
├── download.php
├── index.php
├── logout.php
├── setup.php
├── README.md
└── README.fa.md
```

---

## 🔒 Security & Privacy

PrivateChat includes application-level security features:

- CSRF protection
- File upload validation
- Optional shared-password authentication
- Configuration file protection
- Restricted direct access to uploaded files

For better security:

- Always use HTTPS.
- Use a strong chat password.
- Keep PHP and MySQL updated.
- Never publish your database credentials.
- Never upload config.local.php to GitHub.
- Keep shared deletion disabled unless needed.

**Note:** PrivateChat does not provide end-to-end encryption or individual room access controls. Without a shared password, guest access is public.

---

## 🔄 Manual Configuration & Updates

Copy config.example.php to config.local.php and enter your database configuration.

Run:

```bash
php setup.php --upgrade
```

Always back up your database and application files before upgrading.

---

## 🖥️ Local Development

Start the PHP development server:

```bash
php -S 127.0.0.1:8080 dev/router.php
```

Open the application:

```text
http://127.0.0.1:8080
```

---

## ❓ Frequently Asked Questions

### Can I host PrivateChat on shared hosting?

Yes, as long as your hosting supports PHP and MySQL.

### Can I host PrivateChat on GitHub Pages?

No. GitHub Pages does not support PHP or MySQL.

### Do I need Node.js or Composer?

No. PrivateChat does not require either for deployment.

### Can I customize the application?

The application includes five built-in themes and configurable settings. Source code reuse is subject to the applicable license.

---

## 🐛 Bug Reports & Suggestions

Found a bug or have a feature suggestion?

[Open an Issue](https://github.com/trippleskill/PrivateChat/issues)

---

## 📌 Project Information

| Information | Details |
| --- | --- |
| Project | PrivateChat |
| Version | v3.0.2 |
| Backend | PHP |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL / MariaDB |
| Deployment | Self-Hosted |
| Published by | masterskill |

---

## 👤 Publisher

**masterskill**

[![GitHub](https://img.shields.io/badge/GitHub-masterskill-181717?style=for-the-badge&logo=github)](https://github.com/trippleskill)

---

## ⭐ Support the Project

If you find PrivateChat useful, consider giving this repository a star!

[![Star](https://img.shields.io/github/stars/trippleskill/PrivateChat?style=for-the-badge&logo=github&color=yellow)](https://github.com/trippleskill/PrivateChat)

---

## 🔗 Quick Links

- [GitHub Repository](https://github.com/trippleskill/PrivateChat)
- [Latest Release](https://github.com/trippleskill/PrivateChat/releases/tag/v3.0.2)
- [Report an Issue](https://github.com/trippleskill/PrivateChat/issues)
- [Persian Documentation](README.fa.md)

---

**PrivateChat v3.0.2 | Published by masterskill ❤️**
