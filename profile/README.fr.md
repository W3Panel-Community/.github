<div align="center">

# W3Panel

[English](https://github.com/W3Panel-Community) · **Français**

**Panneau d'hébergement web libre pour Debian 13 et Ubuntu 26.04, écrit en Go.**

[![Version](https://img.shields.io/github/v/release/W3Panel-Community/w3panel?label=version)](https://github.com/W3Panel-Community/w3panel/releases/latest)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0--only-blue)](https://github.com/W3Panel-Community/w3panel/blob/main/LICENSE)
![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?logo=ubuntu&logoColor=white)

![nginx](https://img.shields.io/badge/nginx-HTTP%2F3-009639?logo=nginx&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-5.6--8.5-777BB4?logo=php&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-assistants_IA-6E56CF?logo=anthropic&logoColor=white)

</div>

W3Panel administre un serveur d'hébergement depuis un navigateur, une API REST ou la ligne de commande.

### Points forts

- **Sites cloisonnés** : chaque site a son compte Linux, son PHP-FPM, ses limites de ressources et, à la demande, son Redis.
- **Sécurité d'abord** : aucun service en root, pare-feu applicatif et antivirus intégrés, double authentification.
- **Fiable** : création des sites et mises à jour avec retour arrière automatique en cas d'échec.
- **Léger** : un seul binaire Go qui sert lui-même le panneau en HTTPS, sans serveur web devant.
- **Prêt pour l'IA** : un assistant IA peut travailler sur un site par MCP, sans jamais obtenir plus de droits.
- **Tout automatisable** : les actions courantes sont aussi possibles par l'API REST et la ligne de commande.
- **Libre** : sous licence GPL-3.0.

### Fonctions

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

[Code source](https://github.com/W3Panel-Community/w3panel) · [Versions](https://github.com/W3Panel-Community/w3panel/releases) · [Documentation](https://github.com/W3Panel-Community/w3panel/blob/main/W3Panel/docs/fr/README.md)

---

W3Panel est développé par **Siladel**.
