<div align="center">

<img src="assets/logo.jpeg" alt="Logo du projet : un pot de miel hexagonal lumineux au centre d'un réseau de radars et de connexions" width="320" />

# HONEYPOT RÉSEAU

### *Piéger les attaquants. Les observer. Les comprendre.*

Un honeypot déployé dans un réseau simulé sous GNS3, et un tableau de bord web qui montre en direct ce que font les pirates.

<br/>

<p align="center">
  <img src="https://img.shields.io/badge/statut-en%20construction-F59E0B?style=for-the-badge" alt="Statut" />
  <img src="https://img.shields.io/badge/honeypot-Cowrie-06B6D4?style=for-the-badge" alt="Honeypot" />
  <img src="https://img.shields.io/badge/simulation-GNS3-1E40AF?style=for-the-badge" alt="Simulation" />
  <img src="https://img.shields.io/badge/conteneurs-Docker-2496ED?style=for-the-badge\&amp;logo=docker\&amp;logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/backend-Django-092E20?style=for-the-badge\&amp;logo=django\&amp;logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/IUT-Ngaound%C3%A9r%C3%A9-0F9D8A?style=for-the-badge" alt="IUT" />
</p>

<br/>

[Le pitch](#le-pitch-en-30-secondes) · [Objectifs](#objectifs) · [Fonctionnement](#fonctionnement) · [Architecture](#architecture) · [Tableau de bord](#le-tableau-de-bord) · [Équipe](#équipe) · [Feuille de route](#feuille-de-route) · [Démarrage rapide](#démarrage-rapide) · [Git](#travailler-ensemble-avec-git) · [Éthique](#sécurité-et-éthique)

</div>

\---

## Le pitch en 30 secondes

> \*\*Imaginez un piège.\*\*
> Un serveur qui a l'air vrai, qui répond comme un vrai, qui accepte même les mots de passe les plus faibles. Un pirate s'y connecte, persuadé d'avoir trouvé une proie facile.
>
> Il ne sait pas que \*\*chaque touche qu'il tape est enregistrée\*\*, que \*\*chaque mot de passe qu'il essaie est noté\*\*, et que \*\*tout cela s'affiche en direct sur un tableau de bord\*\* que nous regardons.
>
> Il croit attaquer un système. En réalité, \*\*c'est lui qu'on étudie.\*\*

C'est exactement ce que ce projet construit : un **honeypot** (un « pot de miel » informatique) placé dans un réseau simulé, relié à une **interface web** qui transforme des lignes de logs en histoires lisibles : qui attaque, comment, avec quels outils et avec quelle méthode.

\---

## Pourquoi ce projet

Ce projet d'intégration est conduit par un groupe de quatre étudiants en **réseau et sécurité informatique** à l'**IUT de Ngaoundéré**. Il rassemble dans un même travail ce que nous apprenons séparément :

|Ce qu'on apprend en cours|Où on l'utilise ici|
|-|-|
|Adressage IP, sous-réseaux, routage|La topologie du labo : zones, routeur, plan d'adressage|
|Pare-feu, NAT, filtrage|Les règles `iptables`, la redirection DNAT, l'isolation de la DMZ|
|Services réseau (SSH, Telnet...)|Les faux services que le honeypot expose|
|Sécurité offensive et défensive|Les attaques de test, puis la lecture de leurs traces|
|Développement web et bases de données|Le backend et le tableau de bord|

Un honeypot est aussi un **outil défensif réel** : les entreprises et les centres de sécurité s'en servent pour détecter des intrusions et comprendre les techniques des attaquants.

> \[!NOTE]
> Ce dépôt est un \*\*projet pédagogique\*\*. Tout se passe dans un labo isolé que nous possédons. Voir la section \[Sécurité et éthique](#sécurité-et-éthique).

\---

## Objectifs

À la fin du projet, nous aurons :

* \[ ] **Construit un réseau segmenté** dans GNS3, avec trois zones : Internet simulé, DMZ et LAN.
* \[ ] **Déployé un honeypot** (Cowrie) qui simule un serveur SSH et Telnet.
* \[ ] **Redirigé le trafic** vers le honeypot avec une règle DNAT, tout en gardant la DMZ **strictement isolée** du LAN.
* \[ ] **Collecté les logs** : connexions, identifiants testés, commandes tapées, fichiers téléchargés.
* \[ ] **Stocké et organisé** ces événements dans une base de données, via un backend.
* \[ ] **Affiché un tableau de bord web** : top des IP, des mots de passe, des commandes, chronologie, replay de session.
* \[ ] **Simulé des attaques réalistes** : scan de ports, brute-force, session d'intrusion.
* \[ ] **Analysé le comportement des attaquants** et classé les profils observés.
* \[ ] **Présenté une démo en direct** : une attaque lancée, et son apparition sur le tableau de bord.
* \[ ] **Rédigé un rapport** avec l'analyse et les mesures de sécurité.

**Objectifs bonus**, si le temps le permet : alertes en temps réel (mail ou Telegram), détection d'intrusion légère, rapport généré automatiquement.

\---

## Fonctionnement

Le projet suit le trajet réel d'une attaque contre un serveur SSH. À **chaque étape**, le honeypot laisse une trace exploitable.

```mermaid
sequenceDiagram
    autonumber
    participant A as Attaquant
    participant R as Routeur et pare-feu
    participant C as Honeypot Cowrie
    participant B as Backend
    participant D as Tableau de bord

    A->>R: Scan de ports (nmap)
    R->>C: Redirection DNAT du port 22
    C-->>B: Événements de connexion
    A->>C: Essais de mots de passe (brute-force)
    C-->>B: cowrie.login.failed (série)
    A->>C: Connexion acceptée
    C-->>B: cowrie.login.success
    A->>C: Commandes tapées, fichiers téléchargés
    C-->>B: cowrie.command.input et file\_download
    B->>D: Données organisées
    D-->>D: Carte, classements, replay de session
```

### Les quatre étapes d'une attaque

|#|Étape|Ce que fait l'attaquant|La trace que nous récupérons|
|:-:|-|-|-|
|**1**|**Reconnaissance**|Scanne des adresses pour trouver des ports ouverts (`nmap`)|Beaucoup de connexions très courtes, sans identification|
|**2**|**Brute-force**|Essaie des milliers de couples identifiant et mot de passe (`hydra`)|Une série de `cowrie.login.failed` depuis la même IP|
|**3**|**Accès**|Un couple fonctionne et la session s'ouvre|`cowrie.login.success`|
|**4**|**Post-compromission**|Explore le système, puis télécharge un outil (`wget`, `curl`)|`cowrie.command.input` et `cowrie.session.file\_download`|

### Trois profils d'attaquants à reconnaître

|Profil|Comportement|Ce que montrera le tableau de bord|
|-|-|-|
|**Scanner**|Sonde les ports, ne tente aucune connexion réelle|Beaucoup d'IP, aucune session|
|**Brute-forceur**|Essaie un grand nombre de mots de passe|Pic de `login.failed` sur une courte durée|
|**Intrus actif**|Entre, tape des commandes, télécharge des fichiers|Sessions longues, liste de commandes, fichiers récupérés|

### Les événements Cowrie à connaître

|Événement|Signification|
|-|-|
|`cowrie.session.connect`|Une connexion démarre|
|`cowrie.login.failed`|Mot de passe refusé|
|`cowrie.login.success`|Mot de passe accepté|
|`cowrie.command.input`|L'attaquant a tapé une commande|
|`cowrie.session.file\_download`|L'attaquant a téléchargé un fichier|
|`cowrie.session.closed`|La session se termine|

<details>
<summary><b>Exemple d'événement JSON (cliquer pour déplier)</b></summary>

<br/>

Cowrie écrit un événement par ligne, au format JSON :

```json
{"eventid": "cowrie.login.success", "username": "root", "password": "123456", "src\_ip": "10.0.1.10", "session": "a1b2c3d4", "timestamp": "2026-11-28T10:12:03.000000Z"}
```

</details>

\---

## Architecture

> \[!IMPORTANT]
> Le schéma ci-dessous est une \*\*proposition de départ\*\*. Le plan d'adressage précis sera défini en \*\*semaine 2\*\*.

```mermaid
flowchart LR
    A\["Attaquant<br/>conteneur Alpine<br/>nmap et hydra"]
    R{{"Routeur et pare-feu<br/>iptables et DNAT"}}
    subgraph DMZ\["Zone DMZ"]
        H\["Honeypot Cowrie"]
    end
    subgraph LAN\["Zone LAN"]
        L\["Vraies machines"]
    end
    B\["Backend Django<br/>et base de données"]
    D\["Tableau de bord web"]

    A -->|"SSH port 22"| R
    R -->|"DNAT vers Cowrie"| H
    R --- L
    H -.->|"DMZ vers LAN : interdit"| L
    H -->|"logs JSON, seul flux autorisé"| B
    B --> D

    classDef attacker fill:#FEF2F2,stroke:#DC2626,color:#7F1D1D
    classDef pot fill:#FFF7E0,stroke:#F59E0B,color:#451A03
    classDef safe fill:#F1F5F9,stroke:#64748B,color:#1F2937
    classDef app fill:#ECFEFF,stroke:#06B6D4,color:#0E7490
    class A attacker
    class H pot
    class L safe
    class B,D app
```

|Zone|Rôle|Règle d'or|
|-|-|-|
|**Internet simulé**|Héberge l'attaquant du labo|Tout y est autorisé : c'est notre « méchant »|
|**DMZ**|Héberge le honeypot, exposé et sacrifiable|Il **ne doit jamais** pouvoir atteindre le LAN|
|**LAN**|Représente les vraies machines à protéger|Aucune donnée réelle, aucun fichier du projet dans le honeypot|

### Pourquoi des conteneurs Docker plutôt que des VM

L'objectif est une démo **très légère**, qui tourne sur un ordinateur d'étudiant : attaquant, routeur et honeypot sont des **conteneurs** dans GNS3, ce qui représente de l'ordre de quelques centaines de Mo de mémoire au total (valeurs approximatives). Seul cas particulier : sous **Windows ou macOS**, GNS3 a besoin de sa **GNS3 VM** (environ 2 Go de RAM) pour exécuter les conteneurs Docker.

\---

## Le tableau de bord

Ce que l'interface web doit permettre de voir :

|Fonctionnalité|Ce que l'on y découvre|
|-|-|
|**Carte des attaques**|D'où viennent les connexions|
|**Top des IP**|Les sources les plus actives|
|**Top des identifiants et mots de passe**|Ce que les attaquants essaient en premier|
|**Top des commandes**|Ce qu'ils font une fois « entrés »|
|**Chronologie**|Les pics d'activité dans le temps|
|**Replay de session**|Rejouer, commande après commande, une intrusion complète|
|**Profil de l'attaquant**|Scanner, brute-forceur ou intrus actif|

> \[!NOTE]
> En labo, les adresses IP sont privées : il n'y a donc \*\*pas de vraie localisation géographique\*\*. La carte sera alimentée avec des événements d'exemple, \*\*clairement présentés comme une simulation\*\* lors de la démo.

\---

## Technologies

|Domaine|Outil|À quoi il sert|
|-|-|-|
|Simulation réseau|**GNS3**|Dessiner et faire tourner la topologie|
|Conteneurs|**Docker**|Faire tourner attaquant, routeur et honeypot légèrement|
|Honeypot|**Cowrie**|Simuler un serveur SSH et Telnet et enregistrer tout ce qui s'y passe|
|Pare-feu et NAT|**iptables**|Filtrer, rediriger (DNAT) et isoler la DMZ|
|Attaques de test|**nmap**, **hydra**, **ssh**|Générer des données réalistes|
|Backend|**Django (Python)**|Recevoir, nettoyer et stocker les événements|
|Base de données|**PostgreSQL** ou SQLite|Conserver l'historique des attaques|
|Interface|**HTML, JavaScript, Chart.js, Leaflet**|Graphiques et carte du tableau de bord|
|Collaboration|**Git et GitHub**|Travailler à quatre sans se marcher dessus|

> \[!NOTE]
> Cette liste est la \*\*stack prévue\*\*. Elle pourra évoluer pendant le projet : tout changement important sera noté dans le dossier `docs/`.

\---

## Équipe

Un rôle principal pour chacun, pour avancer vite. Chacun touche un peu à tout, pour que **les quatre comprennent l'ensemble du projet**.

|Membre|Rôle principal|Responsabilités|
|-|-|-|
|**Aboubakar Ibrahim** (guide)|Honeypot et coordination|Cowrie, cohérence d'ensemble, démo finale, accompagnement du groupe|
|**\[Prénom Nom]**|Réseau|Topologie GNS3, plan d'adressage, pare-feu `iptables`, règle DNAT|
|**\[Prénom Nom]**|Backend et données|API Django, base de données, réception et nettoyage des logs|
|**\[Prénom Nom]**|Tableau de bord et attaques|Interface web, scénarios d'attaque de test|

**Encadrant :** `\[Nom de l'encadrant]`

> \[!TIP]
> Les rôles sont une \*\*proposition de départ\*\*, à confirmer ensemble selon les envies de chacun. Rien n'empêche d'échanger.

\---

## Feuille de route

Le projet est prévu sur **quatre semaines**. Les dates exactes seront ajustées selon le calendrier de l'IUT.

```mermaid
flowchart LR
    S1\["Semaine 1<br/>Apprendre"] --> S2\["Semaine 2<br/>Construire le réseau"]
    S2 --> S3\["Semaine 3<br/>Collecter les données"]
    S3 --> S4\["Semaine 4<br/>Visualiser et présenter"]

    classDef w fill:#ECFEFF,stroke:#06B6D4,color:#0E7490
    class S1,S2,S3,S4 w
```

### Semaine 1 : apprendre ensemble

*Aucune construction encore : on **comprend avant de construire**.*

* \[ ] Rappels réseau : IP, ports, TCP, SSH, pare-feu, DNAT, DMZ
* \[ ] Comprendre les honeypots et le fonctionnement de Cowrie
* \[ ] Comprendre le déroulement d'une attaque
* \[ ] Prendre en main GNS3 et réussir un premier lab (deux conteneurs qui se pingent)
* \[ ] Lancer Cowrie avec Docker, s'y connecter en SSH, le scanner avec `nmap`, le brute-forcer avec `hydra`
* \[ ] Lire les logs JSON et expliquer ce qu'ils racontent
* \[ ] Lire les règles de sécurité et réussir le quiz (objectif : 8 sur 10)
* \[ ] Faire une démo croisée de trois minutes par membre

📘 **Le support détaillé de cette semaine :** [Honeypot\_Semaine\_1\_Premium.pdf](docs/Honeypot_Semaine_1_Premium.pdf)

### Semaine 2 : construire le réseau

* \[ ] Topologie complète dans GNS3 : attaquant, routeur et pare-feu, DMZ, LAN
* \[ ] Plan d'adressage documenté
* \[ ] Règle DNAT : le port 22 vu par l'attaquant arrive sur Cowrie
* \[ ] Règle d'isolation : **tout trafic DMZ vers LAN est bloqué**
* \[ ] Cowrie qui journalise dans le réseau simulé

### Semaine 3 : collecter les données

* \[ ] Envoi des logs du honeypot vers le backend
* \[ ] Backend Django qui reçoit, nettoie et stocke les événements
* \[ ] Base de données organisée par sessions, IP, identifiants et commandes

### Semaine 4 : visualiser et présenter

* \[ ] Tableau de bord web (classements, chronologie, replay de session)
* \[ ] Scénarios d'attaque pour la démo (scan, brute-force, intrusion)
* \[ ] Classification des profils d'attaquants
* \[ ] Rapport final et préparation de la soutenance
* \[ ] Répétition de la démo en direct

\---

## Démarrage rapide

Cet atelier correspond à la **semaine 1**. Il se fait sur une seule machine, sans GNS3, et permet de voir un honeypot fonctionner en quelques minutes.

**Prérequis :** Docker installé, ainsi que `ssh`, `nmap` et `hydra` (sous Debian ou Ubuntu : `sudo apt install docker.io`).

**1. Lancer le honeypot**

```bash
docker run -d --name cowrie -p 2222:2222 cowrie/cowrie
docker ps
docker logs cowrie
```

Le conteneur doit apparaître avec le statut *Up*.

**2. Jouer l'attaquant**

```bash
ssh -p 2222 root@127.0.0.1
```

Acceptez l'empreinte de la clé, essayez quelques mots de passe, puis, une fois connecté, tapez `whoami`, `ls`, `uname -a`, `cat /etc/passwd`. **Tout est simulé.**

**3. Scanner le honeypot**

```bash
nmap -sV -p 2222 127.0.0.1
```

**4. Simuler un brute-force sur votre propre conteneur**

```bash
printf 'root\\n123456\\nadmin\\npassword\\ntoor\\nqwerty\\n' > mots.txt
hydra -l root -P mots.txt -s 2222 -t 4 ssh://127.0.0.1
```

**5. Lire les traces laissées**

```bash
docker exec cowrie cat /cowrie/cowrie-git/var/log/cowrie/cowrie.json
```

> \[!TIP]
> Le chemin du fichier peut varier selon la version de l'image. Au besoin : `docker exec cowrie find / -name cowrie.json`.

**6. Tout arrêter proprement**

```bash
docker stop cowrie
docker rm cowrie
```

> \[!WARNING]
> `nmap` et `hydra` se lancent \*\*uniquement\*\* contre votre propre conteneur, sur votre propre machine.

\---

## Structure du dépôt

```text
honeypot-reseau/
├── assets/        logo et images du projet
├── docs/          support de formation, schémas, notes, rapport
├── reseau/        topologie GNS3, plan d'adressage, règles iptables
├── honeypot/      configuration de Cowrie, fichiers Docker
├── backend/       API Django, modèles, import des logs
├── frontend/      tableau de bord web
├── scenarios/     scripts d'attaque de test (labo uniquement)
├── .gitignore
└── README.md
```

\---

## Travailler ensemble avec Git

Un seul dépôt **privé** pour le groupe : pas de fichiers qui circulent par messagerie, et chacun voit l'avancement des autres.

### Les règles du jeu

1. **`main` est la branche stable** : on n'y travaille jamais directement.
2. **Une branche par tâche**, nommée `feature/<domaine>-<sujet>`, par exemple `feature/reseau-dnat` ou `feature/backend-import-logs`.
3. **Des commits courts et clairs**, préfixés : `feat:`, `fix:`, `docs:` ou `chore:`.
4. **Une demande de fusion (Pull Request)** pour intégrer son travail, relue par **un autre membre** avant de fusionner dans `main`.
5. **On récupère les changements des autres** avant de commencer à travailler.

### Le cycle de travail en six commandes

```bash
git clone <adresse-du-depot>            # une seule fois, au début
git pull                                 # récupérer le travail des autres
git checkout -b feature/reseau-dnat      # créer sa branche
git add .                                # préparer ses changements
git commit -m "feat: ajoute la règle DNAT du port 22"
git push -u origin feature/reseau-dnat   # envoyer sa branche, puis ouvrir la Pull Request
```

### Ce qu'on ne met jamais dans le dépôt

Ajoutez ces lignes au fichier `.gitignore` :

```text
.env
\*.sqlite3
\_\_pycache\_\_/
node\_modules/
logs/
\*.pcap
```

> \[!CAUTION]
> \*\*Jamais de mot de passe réel, de clé secrète ni de logs contenant des adresses IP qui ne nous appartiennent pas\*\* dans le dépôt, même privé.

\---

## Sécurité et éthique

Un honeypot est un outil **défensif**, mais mal isolé il devient une porte d'entrée vers le vrai réseau. Ces règles sont **obligatoires pour tout le groupe**.

### À toujours faire

* Garder le honeypot dans la DMZ, avec une règle qui **interdit tout trafic de la DMZ vers le LAN**.
* Ne mettre dans le honeypot **aucun vrai mot de passe**, aucune donnée personnelle, aucun fichier du projet.
* Travailler **uniquement** sur les machines et conteneurs de notre labo.
* Faire valider par l'encadrant **toute exposition à Internet**, avant de la faire.

### À ne jamais faire

* Lancer `nmap` ou `hydra` contre une machine qui n'est pas la nôtre : **sans autorisation écrite, c'est une infraction.**
* Exécuter un fichier récupéré par un attaquant : ce peut être un vrai malware. On l'analyse seulement dans un environnement isolé, ou on le laisse de côté.
* Réutiliser dans le honeypot un identifiant utilisé ailleurs.
* Partager hors du groupe des logs contenant des adresses IP réelles sans en parler à l'encadrant.

### Cadre légal

Les adresses IP collectées peuvent être des **données personnelles**, et les attaques informatiques sont encadrées par la loi sur la cybersécurité et la cybercriminalité. Nous demandons à l'encadrant ce qui est autorisé pour un projet pédagogique, et nous le notons dans le rapport.

\---

## Glossaire

|Terme|Définition|
|-|-|
|**Honeypot**|Leurre informatique conçu pour être attaqué et observé|
|**Cowrie**|Honeypot à faible interaction qui simule un serveur SSH et Telnet|
|**Brute-force**|Attaque qui essaie un très grand nombre de mots de passe jusqu'à trouver le bon|
|**DMZ**|Zone réseau tampon, exposée et isolée du réseau interne|
|**DNAT**|Redirection d'un paquet vers une autre adresse ou un autre port|
|**iptables**|Pare-feu intégré à Linux, qui filtre et redirige le trafic|
|**GNS3**|Simulateur de réseaux où l'on branche des machines virtuelles et des conteneurs|
|**Conteneur**|Mini-machine légère qui partage le noyau de son hôte et démarre en secondes|
|**Log**|Ligne de journal qui enregistre un événement|
|**Malware**|Logiciel malveillant (virus, bot, mineur de cryptomonnaie)|

\---

## Questions fréquentes

<details>
<summary><b>Je débute complètement. Par où commencer ?</b></summary>

<br/>

Par le support de la semaine 1 (dossier `docs/`) : il explique chaque notion simplement, avec des analogies, et se termine par un atelier pas à pas. Personne n'a besoin d'être expert au départ.

</details>

<details>
<summary><b>Est-ce dangereux ?</b></summary>

<br/>

Pas si on respecte les règles : le honeypot simule ses services (faible interaction), il est placé dans une zone isolée, et tout se passe dans un labo que nous possédons. Le vrai risque vient d'une mauvaise isolation, c'est pourquoi la règle « DMZ vers LAN interdit » est la plus importante du projet.

</details>

<details>
<summary><b>Va-t-on voir de vraies attaques venant d'Internet ?</b></summary>

<br/>

Pas dans le labo : sans exposition à Internet, les attaques réelles n'arrivent pas, et nous les simulons nous-mêmes. Toute exposition réelle ne se fera qu'avec l'accord de l'encadrant et une isolation vérifiée.

</details>

<details>
<summary><b>Pourquoi Cowrie et pas un honeypot plus complet ?</b></summary>

<br/>

Cowrie est un honeypot à **faible interaction** : les services sont simulés, donc le risque est faible, et il enregistre déjà tout ce dont nous avons besoin (connexions, mots de passe, commandes, fichiers). Un honeypot à forte interaction utilise une vraie machine vulnérable, ce qui est trop risqué pour un projet étudiant.

</details>

\---

## Ressources

* **Cowrie**, le honeypot du projet : [github.com/cowrie/cowrie](https://github.com/cowrie/cowrie)
* **GNS3**, le simulateur réseau : [docs.gns3.com](https://docs.gns3.com)
* **iptables**, la page de manuel, notamment les tables `nat` et `filter`
* **Support de formation de la semaine 1** : [docs/Honeypot\_Semaine\_1\_Premium.pdf](docs/Honeypot_Semaine_1_Premium.pdf)

\---

<div align="center">

### Ils croient attaquer. C'est nous qui observons.

**Projet d'intégration · IUT de Ngaoundéré · Filière Réseau et Sécurité Informatique · 2026**

*Licence : à définir avec l'encadrant.*

</div>

