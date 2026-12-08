<div align="center">

# W3Panel

**Panneau d'hébergement web libre pour Debian 13 et Ubuntu 26.04, écrit en Go.**

[![Version](https://img.shields.io/github/v/release/W3Panel-Community/w3panel?label=version)](https://github.com/W3Panel-Community/w3panel/releases/latest)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0--only-blue)](https://github.com/W3Panel-Community/w3panel/blob/main/LICENSE)
[![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)](https://github.com/W3Panel-Community/w3panel)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?logo=ubuntu&logoColor=white)](https://github.com/W3Panel-Community/w3panel)

![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-HTTP%2F3-009639?logo=nginx&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-5.6--8.5-777BB4?logo=php&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-nvm-5FA04E?logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-11.8-003545?logo=mariadb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-par_site-FF4438?logo=redis&logoColor=white)

![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-HTTP--01_%7C_DNS--01-003A70?logo=letsencrypt&logoColor=white)
![OWASP CRS](https://img.shields.io/badge/OWASP_CRS-4.30.0-000000?logo=owasp&logoColor=white)
![ClamAV](https://img.shields.io/badge/antivirus-ClamAV-5C2D91)
![Git](https://img.shields.io/badge/Git-GitHub_%7C_GitLab_%7C_Bitbucket-F05032?logo=git&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-assistants_IA-6E56CF?logo=anthropic&logoColor=white)
![OpenAPI](https://img.shields.io/badge/API-OpenAPI_3.1-6BA539?logo=openapiinitiative&logoColor=white)
![Langues](https://img.shields.io/badge/langues-33-informational)

![WordPress](https://img.shields.io/badge/WordPress-WP--CLI-21759B?logo=wordpress&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-885630?logo=composer&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)
![rclone](https://img.shields.io/badge/rclone-S3_%7C_Drive_%7C_SFTP-3F79AD?logo=rclone&logoColor=white)
![systemd](https://img.shields.io/badge/systemd-cgroups-30D475?logo=systemd&logoColor=white)
![AppArmor](https://img.shields.io/badge/AppArmor-555)
![arm64](https://img.shields.io/badge/arch-amd64_%7C_arm64-555)

![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?logo=alpinedotjs&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![xterm.js](https://img.shields.io/badge/xterm.js-terminal-222)
![Swagger](https://img.shields.io/badge/Swagger_UI-85EA2D?logo=swagger&logoColor=black)

</div>

W3Panel administre un serveur d'hébergement depuis un navigateur, une API REST ou la ligne de commande.

- **Sites** : PHP 5.6 à 8.5 (un PHP-FPM par site), WordPress, Node.js, Python, statiques, proxy inverse
- **Applications** : WordPress (WP-CLI, multisite), Laravel, Symfony, Drupal, Joomla, CodeIgniter et d'autres modèles de vhost
- **Serveur web** : nginx avec HTTP/3, cache de pages, plusieurs domaines par site
- **Bases de données** : MariaDB, PostgreSQL, SQLite, avec Adminer intégré
- **Cache** : Redis propre à chaque site
- **Git** : GitHub, GitLab, Bitbucket ou serveur personnel
- **MCP** : fichiers, bases et journaux d'un site ouverts à un assistant IA (Model Context Protocol), par jeton propre au site
- **Console** : terminal du site dans le navigateur
- **Certificats** : Let's Encrypt (HTTP-01, DNS-01 et ACME-DNS intégré)
- **Sécurité** : ModSecurity et OWASP CRS, ClamAV, UFW, protection des connexions, double authentification
- **Accès** : SSH, SFTP, FTPS
- **Sauvegardes** : rclone (S3, Google Drive, SFTP), chiffrement `age`, instantanés cloud et ZFS
- **Ressources** : limites de mémoire, de processeur et de disque par site (systemd)
- **Cloudflare** : trafic limité à Cloudflare, adresse réelle des visiteurs
- **Supervision** : tableau de bord du serveur et de chaque site, sonde de disponibilité des sites
- **Alertes** : e-mail (SMTP, OAuth) et webhook signé : disque, mémoire, services, sites, sauvegardes
- **Reprise** : un serveur perdu est recréé depuis sa sauvegarde distante
- **Plateformes** : amd64 et arm64, paquet Debian
- **Automatisation** : API REST (OpenAPI 3.1), CLI `wpanelctl`
- **Interface** : 8 thèmes, 33 langues, adaptée au téléphone ; Tailwind CSS, Alpine.js, Vite

### Installation

Sur un serveur neuf, en root :

```bash
curl -fsSL https://w3panel.siladel.fr/release/install | sudo bash
```

### Liens

[Code source](https://github.com/W3Panel-Community/w3panel) · [Versions](https://github.com/W3Panel-Community/w3panel/releases) · [Documentation](https://github.com/W3Panel-Community/w3panel/blob/main/W3Panel/docs/README.md)

---

W3Panel est développé par **Siladel**.
