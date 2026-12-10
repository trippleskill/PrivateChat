# Private Chat | چت خصوصی

Lightweight, self-hosted multi-user chat for PHP and MySQL. No Composer, npm, build step, external fonts or CDN required. [راهنمای فارسی](README.fa.md)

## Features

- Public and named rooms, online presence, 12 profile moods.
- Text, replies, likes, copy, editing, deletion and file sharing (images, video, audio, PDF, TXT; up to 100 MiB, subject to server limits).
- Five themes (General, Kitty, Moon, Orca, Code) and four languages (Persian, English, Arabic, Russian).
- Web installer, optional shared password, incremental polling, validated uploads and CSRF protection.

## Installation

1. Prepare PHP 8.1+ with `pdo_mysql`, `mbstring`, `fileinfo`, and MySQL or MariaDB. Apache 2.4 with `.htaccess` enabled and HTTPS is recommended.
2. Create an empty database and a database user with schema creation and read/write permissions. Upload all project files, including hidden files. Allow PHP to write the project directory during installation and `uploads/` for attachments. Do not use world-writable permissions.
3. Restrict public access until setup is complete. Open `setup.php` (the main page redirects there before installation), enter your own database settings and install. The installer creates the tables and writes `config.local.php`, then locks itself.
4. Open `index.php`. The chat password is optional; blank allows any visitor to enter. To require a password, set a unique password of at least 12 characters during setup. Sample messages and shared deletion are **off by default**.
5. After setup, restrict write access to the project directory while keeping `uploads/` writable and local configuration readable by PHP.

The repository contains no installed configuration, database dump, existing messages or user uploads. Never commit `config.local.php`, database backups or uploaded files. For manual configuration, copy `config.example.php` to `config.local.php`, fill in your own settings and run `php setup.php --upgrade`. Back up existing installations before upgrading.

## Security and hosting

Guest mode is public. Named rooms do not have individual access controls. This application uses shared-password authentication, not personal accounts or end-to-end encryption. For private conversations, use HTTPS and a strong shared password. Shared deletion is off by default. Keep direct access to uploads and configuration blocked. On Nginx configure equivalent rules for hidden files, config files, uploads, dev and tests; `.htaccess` only applies to Apache. GitHub hosts the source; GitHub Pages cannot execute PHP/MySQL.

## Development

Run locally using `php -S 127.0.0.1:8080 dev/router.php`. Optional synthetic data can be selected in the installer or added to an empty test database using `php dev/seed-demo.php --demo`. The UI displays the newest 50 messages. Run `php tests/helpers.php`, `node --check js/chat.js` and `node --check js/login.js`. GitHub Actions runs lint and HTTP integration against a disposable MySQL database. The live integration test was not run in the packaging environment.

Version: 3.0.2 (clean GitHub distribution). Choose a license you have the right to grant before publishing.
