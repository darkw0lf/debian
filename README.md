# debian

Boîte à outils d'administration et de sécurisation de serveurs **Debian** : scripts d'installation, pare-feu, VPN, détection d'intrusion, supervision et exemples de configuration utilisés en formation.

## Contenu

### Installation de services

| Fichier | Rôle |
|---|---|
| `docker_install.sh` | Installe Docker Engine et le plugin Compose depuis le dépôt officiel Docker |
| `install_wazuh.sh` | Installe une plateforme **Wazuh** tout-en-un (indexer, manager, dashboard) avec génération des certificats |
| `openvpn.sh` | Récupère et lance le script d'installation [openvpn-install](https://github.com/angristan/openvpn-install) |
| `sources.list` | Dépôts APT Debian 10 (buster) |
| `user.sh` | Crée un groupe et un utilisateur `formation` avec son répertoire de travail |

### Pare-feu et réseau

| Fichier | Rôle |
|---|---|
| `iptables.sh` | Politique par défaut DROP : loopback, connexions établies, SSH limité au réseau d'administration, HTTP/HTTPS |
| `firewall.sh` | Règles iptables d'un serveur de production (SSH sur le port 555, DNS, web, SMTP, IMAP, API Wazuh 55000). L'adresse IP du serveur est codée en dur : à adapter avant usage |
| `nftables.sh` | Équivalent en syntaxe **nftables** moderne (avec limitation ICMP et journalisation des rejets) |
| `strongswan.sh` | Exemple de configuration IPsec site à site (`/etc/ipsec.conf`) avec **strongSwan** |
| `wireguard_client.sh` | Exemple de `wg0.conf` client **WireGuard** en full tunnel |
| `mac.sh` | Change aléatoirement l'adresse MAC d'une interface |

### Sécurité et détection

| Fichier | Rôle |
|---|---|
| `suricata.yaml` | Extraits clés de configuration **Suricata** (réseaux, sortie EVE JSON) |
| `local.rules` | Règles Suricata personnalisées (scan Nmap SYN, tentatives SSH externes…) |
| `nginx.conf` | Serveur nginx durci : TLS 1.2/1.3, suites de chiffrement sûres, OCSP stapling |
| `ldap` | Aide-mémoire `ldapwhoami` / `ldapsearch` et exemple LDIF |
| `encrypt.py` | *tcsteg* de Martin J. Fiedler : stéganographie de volumes TrueCrypt (licence d'origine conservée dans le fichier) |

### Supervision et maintenance

| Fichier | Rôle |
|---|---|
| `check_ddos.py` | Plugin Nagios : alerte selon le nombre de connexions `SYN_RECV` (indice de SYN flood) |
| `nmaptonagios.sh` | Scanne une plage IP avec Nmap et génère les fichiers de configuration d'hôtes Nagios |
| `mem.sh` | Plugin Nagios en Perl (`check_snmp_memory_linux`) : mémoire d'un hôte Linux via SNMP |
| `sa_rules_update.sh` | Met à jour des règles SpamAssassin complémentaires |
| `purge_ram.sh` | Vide les caches mémoire du noyau (`drop_caches`) |
| `sauvegarde.sh` | Sauvegarde `rsync` d'un dossier personnel vers un disque externe |

## Utilisation

Les fichiers `.sh` exécutables se lancent en root (`sudo bash fichier.sh`). Les fichiers `strongswan.sh`, `wireguard_client.sh` et `suricata.yaml` sont des **modèles de configuration** à copier et adapter, pas des scripts.

⚠️ Avant d'appliquer `iptables.sh`, `firewall.sh` ou `nftables.sh` sur une machine distante, vérifiez que votre propre accès SSH est autorisé : la politique par défaut bloque tout le reste.
