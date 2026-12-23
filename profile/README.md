<div align="center">

# W3Panel

**English** · [Français](https://github.com/W3Panel-Community/.github/blob/main/profile/README.fr.md)

**Free and open-source web hosting control panel for Debian 13 and Ubuntu 26.04, written in Go.**

[![Version](https://img.shields.io/github/v/release/W3Panel-Community/w3panel?label=version)](https://github.com/W3Panel-Community/w3panel/releases/latest)
[![License](https://img.shields.io/badge/license-GPL--3.0--only-blue)](https://github.com/W3Panel-Community/w3panel/blob/main/LICENSE)
![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?logo=ubuntu&logoColor=white)

![nginx](https://img.shields.io/badge/nginx-HTTP%2F3-009639?logo=nginx&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-5.6--8.5-777BB4?logo=php&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-AI_assistants-6E56CF?logo=anthropic&logoColor=white)

<br>

<img src="https://raw.githubusercontent.com/W3Panel-Community/.github/main/profile/w3panel-dashboard.png" alt="W3Panel dashboard" width="860">

</div>

W3Panel manages a hosting server from a web browser, a REST API or the command line.

### Highlights

- **Isolated sites**: each site has its own Linux account, PHP-FPM pool, resource limits and, on demand, its own Redis.
- **Security first**: no service runs as root, built-in web application firewall and antivirus, two-factor authentication.
- **Reliable**: site creation and updates roll back automatically if something fails.
- **Lightweight**: a single Go binary serves the panel over HTTPS by itself, with no web server in front.
- **AI-ready**: an AI assistant can work on a site through MCP without ever gaining more rights.
- **Automatable**: common actions are also available through the REST API and the command line.
- **Free software**: licensed under GPL-3.0.

### Features

- **Sites**: PHP 5.6 to 8.5 (one PHP-FPM per site), WordPress, Node.js, Python, static, reverse proxy
- **Applications**: WordPress (WP-CLI, multisite), Laravel, Symfony, Drupal, Joomla, CodeIgniter and other vhost templates
- **Web server**: nginx with HTTP/3, page cache, several domains per site
- **Databases**: MariaDB, PostgreSQL, SQLite, with built-in Adminer
- **Cache**: Redis per site
- **Git**: GitHub, GitLab, Bitbucket or self-hosted
- **MCP**: a site's files, databases and logs opened to an AI assistant (Model Context Protocol), with a token per site
- **Console**: the site's terminal in the browser
- **Certificates**: Let's Encrypt (HTTP-01, DNS-01 and built-in ACME-DNS)
- **Security**: ModSecurity with OWASP CRS, ClamAV, UFW, login protection, two-factor authentication
- **Access**: SSH, SFTP, FTPS
- **Backups**: rclone (S3, Google Drive, SFTP), `age` encryption, cloud and ZFS snapshots
- **Resources**: memory, CPU and disk limits per site (systemd)
- **Cloudflare**: traffic restricted to Cloudflare, real visitor address
- **Monitoring**: server and per-site dashboard, uptime probe for each site
- **Alerts**: email (SMTP, OAuth) and signed webhook: disk, memory, services, sites, backups
- **Recovery**: a lost server is rebuilt from its remote backup
- **Platforms**: amd64 and arm64, Debian package
- **Automation**: REST API (OpenAPI 3.1), `wpanelctl` CLI
- **Interface**: 8 themes, 33 languages, mobile-friendly; Tailwind CSS, Alpine.js, Vite

### Installation

On a fresh server, as root:

```bash
curl -fsSL https://w3panel.siladel.fr/release/install | sudo bash
```

### Links

[Source code](https://github.com/W3Panel-Community/w3panel) · [Releases](https://github.com/W3Panel-Community/w3panel/releases) · [Documentation](https://github.com/W3Panel-Community/w3panel/blob/main/W3Panel/docs/en/README.md)

---

W3Panel is developed by **Siladel**.
