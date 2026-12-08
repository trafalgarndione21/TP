# TP 2 — Architectures 2-tiers et 3-tiers comparées

**ACSW (Applications Client-Serveur et Web) — Licence 2 Réseaux et Télécommunications**
UCAD (Université Cheikh Anta Diop de Dakar) · École Supérieure Polytechnique (ESP) · Département Génie Informatique

Enseignant : Dr Keba GUEYE

## Auteurs (binôme)

Ce TP a été réalisé en binôme par :

| Nom | Contribution |
|---|---|
| **Ibrahim Stephen DIOUF** | Réalisation du TP en binôme : mise en place des deux VM et de la base, application 2-tiers et 3-tiers, évolution de la règle métier, mesures de volume, pare-feu, compte rendu |
| **Patrick Michel NDIONE** | Réalisation du TP en binôme : mise en place des deux VM et de la base, application 2-tiers et 3-tiers, évolution de la règle métier, mesures de volume, pare-feu, compte rendu |

Classe : L2SRTB (Licence 2 Réseaux et Télécommunications). Manipulations réalisées le 8 décembre 2026.

## Objectif

Comparer **la même application de scolarité** (relevé de notes, moyenne pondérée par les crédits, décision VALIDÉ / NON VALIDÉ, classement) réalisée selon deux architectures :

- **2-tiers (client lourd)** : le programme Python `client_lourd.py` s'exécute sur le poste de l'utilisateur et interroge directement MariaDB ;
- **3-tiers (application web)** : le navigateur appelle une application Apache + PHP sur VM2, qui interroge MariaDB sur VM1.

La comparaison porte sur quatre points : le déploiement, l'évolution d'une règle métier, le volume de données échangé sur le réseau et la sécurité.

## Architecture

```
2-tiers
  Mac (client_lourd.py v1.0)  ──┐
                                ├── SQL ──► MariaDB, VM1 172.16.12.131 :3306
  VM2 (client_lourd.py v1.1)  ──┘

3-tiers
  Safari (Mac) ── HTTP ──► Apache + PHP, VM2 172.16.12.134 ── SQL ──► MariaDB, VM1 172.16.12.131 :3306
```

| Machine | Adresse IP | Rôle |
|---|---|---|
| Mac (hôte) | — | Tier 1 : `client_lourd.py` (2-tiers), puis navigateur Safari (3-tiers) |
| VM1 (Ubuntu) | 172.16.12.131 | Serveur de données : MariaDB 11.8 |
| VM2 (Ubuntu) | 172.16.12.134 | Serveur d'application : Apache + PHP 8.5 ; second poste client en 2-tiers |

## Contenu du dépôt

```
.
├── README.md                          ← ce fichier
├── compte-rendu/
│   └── Compte_rendu_TP2_keba.pdf      ← réponses aux 16 questions, captures, tableau de synthèse
└── captures/                          ← les 13 captures d'écran des manipulations (numérotées comme dans le compte rendu)
```

## Environnement utilisé

- Mac (macOS) avec **VMware Fusion**, à la place du poste Windows et de VirtualBox prévus par l'énoncé ; les adresses de l'énoncé (192.168.56.x) ont été remplacées dans les fichiers du kit par celles des VM.
- Base `scolarite` recréée avec la structure attendue par le code (tables `etudiant`, `ec`, `note`), le jeu de données du TP 1 n'étant pas disponible : **12 étudiants** (ESP260001 à ESP260012) et **5 EC**. La note de ESP260011 en Mathématiques vaut 6, ce qui permet d'observer l'effet de la règle éliminatoire.
- Comptes MariaDB : `etudiant` (hôte `%`, pour le client lourd) et `app_scolarite` (hôte `172.16.12.134`, pour l'application 3-tiers).

## Réalisation

### Mise en place

![Capture 1](captures/01_ip_vm1.png)

*Capture 1 — Adresse IP de VM1 (172.16.12.131)*

![Capture 2](captures/02_ip_vm2.png)

*Capture 2 — Adresse IP de VM2 (172.16.12.134)*

![Capture 3](captures/03_comptes_mariadb.png)

*Capture 3 — Comptes MariaDB : `etudiant` (%) et `app_scolarite` (172.16.12.134)*

### Partie 1 — L'application en 2-tiers (client lourd)

`client_lourd.py` (version 1.0) est lancé sur le Mac, puis sur VM2 : deux postes clients se connectent directement à MariaDB sur VM1 (port 3306).

![Capture 4](captures/04_client_lourd_v1_0_mac.png)

*Capture 4 — Client lourd v1.0 sur le Mac : relevé de ESP260001 et classement*

- **Où sont les trois couches ?** Présentation (`print` / `input`), logique métier (seuil de validation, moyenne pondérée par les crédits dans `moyenne()`, décision VALIDÉ / NON VALIDÉ, tri et décompte des admis dans `classement()`) et accès aux données (`pymysql.connect` et requêtes SQL) s'exécutent **toutes sur le poste client**. Le serveur MariaDB de VM1 ne fait que stocker les données et répondre aux requêtes SQL.
- **Ce que contient le programme** : l'adresse du serveur, le port, le nom de la base, l'utilisateur et son mot de passe, en clair. Quiconque récupère le fichier peut se connecter à la base avec n'importe quel client MySQL et lire toutes les tables, sans passer par les règles du programme.
- **Déploiement** : sur chacun des 300 postes d'une salle, il faudrait installer Python 3, la bibliothèque `pymysql` et le programme, puis refaire la mise à jour à chaque modification.

### Partie 2 — La même application en 3-tiers

Apache et PHP sont installés sur VM2, et le dossier `app3tiers` est copié dans `/var/www/html/scolarite`. Le compte `app_scolarite` n'est utilisable que depuis VM2.

![Capture 5](captures/05_curl_config_php.png)

*Capture 5 — `curl -i` sur `inc/config.php` : réponse 200 OK, `Content-Length: 0`*

- **Mêmes résultats dans les deux architectures** : moyenne de ESP260001 = 11,25 et 12 admis sur 12 ; un seul écart d'affichage, ESP260011 à 14,12 en Python et 14,13 en PHP pour une valeur exacte de 14,125 (différence d'arrondi). C'est indispensable : l'expérience compare des architectures, pas des programmes.
- **Poste client** : rien à installer, le navigateur Safari suffit (contre les 300 installations du 2-tiers).
- **`config.php`** : Apache transmet le fichier à PHP, qui l'exécute ; le script ne fait que définir des constantes et n'affiche rien, d'où une réponse vide (`Content-Length: 0`). Le mot de passe reste côté serveur d'application et n'est jamais envoyé au navigateur.
- **Comptes MariaDB** : un seul compte (`app_scolarite`) en 3-tiers quel que soit le nombre d'utilisateurs ; en 2-tiers, un compte par utilisateur ou un compte partagé dont le mot de passe est distribué avec chaque copie du programme.
- **Code source de la page** : ni requête SQL, ni règle de calcul, ni identifiants ; le navigateur ne reçoit que du HTML déjà généré par VM2.

### Partie 3 — Faire évoluer une règle métier (version 1.1)

Nouvelle règle : une note **strictement inférieure à 8** dans un EC empêche la validation, quelle que soit la moyenne (`NOTE_ELIMINATOIRE = 8`).

- **2-tiers** : `client_lourd.py` modifié sur VM2 seulement (constante, règle dans le relevé et dans le décompte des admis, `VERSION = "1.1"`). Le Mac est resté en version 1.0, comme un poste non mis à jour.
- **3-tiers** : `inc/metier.php` modifié **une seule fois**, sur VM2 (constante, règle dans le relevé et dans le classement, `VERSION_APPLI = '1.1'`).

![Capture 6](captures/06_mac_v1_0_esp260011_valide.png)

*Capture 6 — Mac (client v1.0) : ESP260011 VALIDÉ, Admis 12 / 12*

![Capture 7](captures/07_vm2_v1_1_esp260011_non_valide.png)

*Capture 7 — VM2 (client v1.1) : ESP260011 NON VALIDÉ, Admis 11 / 12*

![Capture 8](captures/08_3tiers_releve_v1_1.png)

*Capture 8 — Application 3-tiers (v1.1) : relevé de ESP260011, NON VALIDÉ*

![Capture 9](captures/09_3tiers_classement_v1_1.png)

*Capture 9 — Application 3-tiers (v1.1) : classement, Admis 11 / 12*

| Poste | Version | ESP260011 | Admis |
|---|---|---|---|
| Mac (2-tiers) | 1.0 | VALIDÉ | 12 / 12 |
| VM2 (2-tiers) | 1.1 | NON VALIDÉ | 11 / 12 |
| Tous les postes (3-tiers) | 1.1 | NON VALIDÉ | 11 / 12 |

En 2-tiers, le même étudiant avec les mêmes données reçoit deux décisions différentes selon le poste utilisé : contestations, recours, erreurs de relevés. En 3-tiers, **un seul fichier sur une seule machine** a été modifié et tous les utilisateurs en ont bénéficié immédiatement.

### Partie 4 — Volume de données et réseau

Le script `volume.sql` est exécuté sur VM1 : **20 012 étudiants et 100 060 notes** (20 000 étudiants fictifs × 5 EC, plus les 60 notes de départ). L'énoncé annonce 120 000 notes car il suppose 6 EC ; la base en compte 5 ici, ce qui ne change pas la conclusion. Le volume est ensuite annulé avec `volume_annuler.sql` (60 notes restantes).

![Capture 10](captures/10_mesures_volume.png)

*Capture 10 — Mesures : client lourd (100 060 lignes, 2004,2 Kio) et `curl` 3-tiers (1 311 octets)*

| Mesure | 2-tiers | 3-tiers |
|---|---|---|
| Reçu par le poste client | 100 060 lignes, 2004,2 Kio (≈ 2 Mo) | 1 311 octets (une page HTML) |
| Temps de calcul du classement | 684 ms pour rapatrier les lignes (le calcul Python vient en plus) | 0,27 s au total (calcul, page, transfert) |
| Machine qui calcule | Le poste client (Mac) | VM2 et VM1 (le SGBD) |

Le 3-tiers transmet **environ 1 500 fois moins de données**. Pour 300 postes sur une liaison à 10 Mbit/s : ≈ 600 Mo, soit environ 8 minutes de liaison saturée en 2-tiers, contre ≈ 400 Ko (moins d'une seconde) en 3-tiers. La mesure du trafic repose sur le compteur `Bytes_sent` de MariaDB (`SHOW SESSION STATUS`), lu avant et après la requête : il est tenu côté serveur et compte exactement ce qui a été transmis.

### Partie 5 — Sécurité : fermer l'accès direct à la base

Sur VM1, le pare-feu `ufw` n'autorise le port 3306 que depuis VM2 (172.16.12.134), puis est activé.

![Capture 11](captures/11_ufw_regles.png)

*Capture 11 — Règles `ufw` sur VM1 : 3306 autorisé depuis 172.16.12.134, refusé pour les autres*

![Capture 12](captures/12_client_lourd_timeout.png)

*Capture 12 — Client lourd du Mac : connexion impossible (`timed out`)*

- **2-tiers** : le client lourd du Mac échoue (`Can't connect to MySQL server on 172.16.12.131 (timed out)`). Cette protection ne peut pas s'appliquer en 2-tiers, puisque chaque poste doit joindre la base directement.
- **3-tiers** : l'application web continue de fonctionner dans Safari, car VM2 reste autorisée et c'est elle qui interroge la base.
- **Autres risques du client lourd** : identifiants distribués avec le programme et règles métier contournables ou postes non à jour ; en 3-tiers, ils restent dans `config.php` sur VM2 et les règles sont appliquées côté serveur, en une seule version.

![Capture 13](captures/13_ufw_disable.png)

*Capture 13 — Pare-feu remis en état (`ufw disable`) à la fin du TP*

## Synthèse

| Critère | 2-tiers | 3-tiers |
|---|---|---|
| Logiciel à installer sur chaque poste | Python, `pymysql` et le programme | Un navigateur (déjà présent) |
| Déploiement d'une nouvelle règle | Mise à jour de chaque poste (le Mac est resté en v1.0) | 1 fichier sur VM2, effet immédiat pour tous |
| Cohérence entre utilisateurs | Non : VALIDÉ et 12 admis contre NON VALIDÉ et 11 admis | Oui : même résultat pour tous |
| Trafic réseau côté client | Élevé : 2004,2 Kio (100 060 lignes) | Faible : 1 311 octets |
| Exposition du SGBD et des mots de passe | Directe ; mot de passe chez chaque client | Cachée ; un seul compte limité à VM2 |
| Charge des serveurs | Légère sur les serveurs, lourde sur les clients | Plus forte sur VM2 et VM1 |
| Simplicité de développement | Plus simple : un seul programme | Plus complexe : plusieurs fichiers et deux serveurs |

**Conclusion.** Le 2-tiers reste acceptable pour un petit nombre de postes, sur un réseau de confiance, avec des règles qui évoluent peu (logiciel de caisse d'une boutique, poste de saisie d'un laboratoire). Pour un service de scolarité utilisé par toute l'université, le 3-tiers s'impose : aucun logiciel à installer, une seule copie des règles de gestion, une base fermée au réseau, un trafic très réduit et un accès possible depuis n'importe où.

## Compte rendu

Le détail des réponses aux 16 questions (Q1 à Q16) se trouve dans [`compte-rendu/Compte_rendu_TP2_keba.pdf`](compte-rendu/Compte_rendu_TP2_keba.pdf).
