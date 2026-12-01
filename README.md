# TP 1 — Le modèle client-serveur

**ACSW (Applications Client-Serveur et Web) — Licence 2 Réseaux et Télécommunications**
UCAD · École Supérieure Polytechnique · Département Génie Informatique — Année universitaire 2026-2027

Enseignant : Dr Keba GUEYE

## Auteurs (binôme)

Ce TP a été réalisé en binôme par :

| Nom | Réalisation |
|---|---|
| **Ibrahim Stephen Diouf** | Mise en place de l'environnement, installation et configuration des serveurs, tests depuis les clients, observations réseau, compte rendu |
| **Patrick Michel Ndione** | Mise en place de l'environnement, installation et configuration des serveurs, tests depuis les clients, observations réseau, compte rendu |

## Objectif

Mettre en place **deux serveurs sur une même machine virtuelle (VM1)** — un serveur de base de données **MariaDB** et un serveur web **Apache** — puis les interroger depuis **deux clients** (le poste Windows et une seconde VM) afin d'observer le modèle client-serveur :

- rendre un service joignable à travers le réseau (adresse d'écoute, port, pare-feu) ;
- identifier les rôles : qui écoute, qui se connecte, qui détient les données, qui décide des droits ;
- observer côté serveur plusieurs clients simultanés ;
- comparer deux protocoles : MariaDB (connexion persistante) et HTTP (requête-réponse) ;
- constater les limites du modèle : point unique de défaillance et trafic en clair.

## Architecture

```
  Windows 192.168.56.1  ──┐
  (HeidiSQL, navigateur)  │
                          ├── réseau privé hôte VMware (VMnet2, 192.168.56.0/24)
  VM2 192.168.56.12     ──┤
  (client mariadb, curl)  │
                          │
  VM1 192.168.56.11     ──┘
  (MariaDB :3306, Apache :80)
```

| Machine | Adresse | Rôle |
|---|---|---|
| Hôte Windows | 192.168.56.1 | Client 1 : navigateur, HeidiSQL |
| VM1 (Ubuntu) | 192.168.56.11 | Serveur : MariaDB (port 3306) et Apache (port 80) |
| VM2 (Ubuntu) | 192.168.56.12 | Client 2 : client `mariadb`, `curl` |

Chaque VM possède aussi une carte NAT (192.168.204.0/24), utilisée uniquement pour installer les paquets.

## Contenu du dépôt

```
.
├── README.md                              ← ce fichier
├── compte-rendu/
│   └── Compte_rendu_TP1_client_serveur.pdf   ← réponses aux 16 questions, schéma, tableau de synthèse
└── kit/
    ├── scolarite.sql                      ← création de la base scolarite
    ├── utilisateurs_tp1.sql               ← comptes d'accès distant (etudiant, secretariat)
    ├── index.html                         ← page du serveur web
    └── TP1_Modele_Client_Serveur.pdf      ← énoncé du TP
```

## Environnement utilisé

- VMware Workstation, deux VM Ubuntu, réseau privé hôte **VMnet2** (Host-only, sans DHCP)
- MariaDB (serveur sur VM1, client en ligne de commande sur VM2), HeidiSQL 12 sur Windows
- Apache 2.4.66, `curl` 8.18.0, `tcpdump`
- Interface du réseau privé sur les VM : `ens37`

## Réalisation

### Partie 0 — Environnement

Création du réseau VMnet2, ajout d'une seconde carte réseau à chaque VM, adresses fixes `192.168.56.11/24` (VM1) et `192.168.56.12/24` (VM2), test de communication par `ping` depuis Windows, copie du kit sur VM1 avec `scp`.

### Partie 1 — Préparer le serveur (VM1)

```bash
sudo mariadb < tp1/scolarite.sql
sudo mariadb
```

La base `scolarite` contient **30 étudiants, 6 EC et 180 notes** (une note par étudiant et par EC), répartis dans quatre tables : `filiere`, `etudiant`, `ec`, `note`. Le schéma relationnel (clés primaires et étrangères) est dans le compte rendu. `ps -ef | grep -i mariadb` montre que le client (`mariadb`) et le serveur (`mariadbd`) sont deux processus distincts.

### Partie 2 — Ouvrir le service au réseau

1. Première connexion depuis Windows : **erreur 10061** (connexion refusée), car MariaDB n'écoute que sur `127.0.0.1:3306`.
2. Modification de `bind-address` en `0.0.0.0` dans `/etc/mysql/mariadb.conf.d/50-server.cnf`, puis :
   ```bash
   sudo systemctl restart mariadb
   sudo ss -tlnp | grep 3306        # LISTEN sur 0.0.0.0:3306
   ```
3. Création des comptes distants : `sudo mariadb < tp1/utilisateurs_tp1.sql` (`etudiant` : consultation seule ; `secretariat` : lecture de la base, écriture sur la table `note`, pour `192.168.56.%`).
4. Pare-feu `ufw` inactif : aucune règle à ajouter.
5. Connexion réussie avec `etudiant` depuis Windows et VM2 : `USER()` = `etudiant@192.168.56.12`, `CURRENT_USER()` = `etudiant@192.168.56.%`.
6. Aucune connexion possible avec `root` depuis le réseau (`Access denied`).

### Partie 3 — Plusieurs clients, un seul serveur

- Deux connexions simultanées observées sur VM1 avec `information_schema.PROCESSLIST` et `ss` : `etudiant` depuis `192.168.56.1:56285` (Windows) et `secretariat` depuis `192.168.56.12:46058` (VM2).
- Les droits sont vérifiés par le serveur : le `DELETE` de `secretariat` est refusé (`ERROR 1142 (42000): DELETE command denied`).

### Partie 4 — Un deuxième service : le serveur web

```bash
sudo cp tp1/index.html /var/www/html/index.html     # VM1
curl -v http://192.168.56.11/                       # VM2
sudo tail -5 /var/log/apache2/access.log            # VM1
```

Requête `GET / HTTP/1.1`, réponse `HTTP/1.1 200 OK` (serveur `Apache/2.4.66`, 1145 octets, soit la taille de `index.html`). Le journal Apache enregistre l'adresse IP du client, l'heure, la requête, le code de réponse, la taille et le logiciel client.

### Partie 5 — Les limites du modèle

- **Point unique de défaillance** : MariaDB arrêté (`sudo systemctl stop mariadb`), toutes les connexions sont refusées ; `tcpdump` montre le client qui envoie des SYN et VM1 qui répond par des RST.
- **Trafic en clair** : analyse de ce qui circule sur le port 3306 sans chiffrement et solutions de protection (TLS/SSL, tunnel SSH, VPN) — voir la question Q15 du compte rendu.

## Résultats principaux

| Observation | Résultat |
|---|---|
| Contenu de la base | 30 étudiants, 6 EC, 180 notes |
| Serveur avant réglage | écoute sur `127.0.0.1:3306` → erreur 10061 depuis Windows |
| Serveur après réglage | écoute sur `0.0.0.0:3306` |
| Compte `etudiant` | `SELECT` uniquement sur `scolarite` |
| Compte `secretariat` | `SELECT` sur `scolarite`, `INSERT`/`UPDATE` sur `note` ; `DELETE` refusé |
| Clients simultanés | Windows (port source 56285) et VM2 (port source 46058) |
| Serveur web | `200 OK`, Apache 2.4.66, 1145 octets |
| Serveur arrêté | refus de connexion (RST) pour tous les clients |

## Compte rendu

Le détail des réponses aux 16 questions (Q1 à Q16), avec les sorties de commandes, se trouve dans [`compte-rendu/Compte_rendu_TP1_client_serveur.pdf`](compte-rendu/Compte_rendu_TP1_client_serveur.pdf).

## Remarques

- L'énoncé suppose VirtualBox ; le TP a été réalisé sous **VMware**, avec le réseau privé hôte VMnet2 configuré sur `192.168.56.0/24` pour conserver exactement les adresses de l'énoncé.
- Sous Windows, le client SQL utilisé est **HeidiSQL** (autorisé par l'énoncé).
- Les mots de passe des comptes `etudiant` et `secretariat` sont les identifiants fictifs fournis par le kit du TP.
