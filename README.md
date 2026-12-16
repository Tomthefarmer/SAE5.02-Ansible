# Projet SAÉ 5.02 Ansible - Piloter un projet informatique

**Objectif du projet** : automatiser le déploiement de conteneurs LXC sous Proxmox avec **Ansible** et les superviser avec Arcane (configuration du conteneur, installation de Docker et du service associé via son `docker-compose.yml`, installation de l'agent Arcane).

### Architecture réseau
![Schéma réseau](docs/schema-reseau.png)
* **VM Debian Ansible** : machine virtuelle Debian sur laquelle sont installés Ansible et le projet.
* **Conteneur LXC Arcane** : serveur Arcane, qui fournit le jeton d'enrôlement des agents et supervise les conteneurs déployés.
* **Conteneurs LXC Yamtrack et Gitea** : deux conteneurs créés par le projet Ansible, qui servent aussi de test.
* **Proxmox** : serveur Proxmox qui héberge les machines virtuelles et les conteneurs.

#### Flux et ports

| Source | Destination | Port | Protocole | Utilisation |
|---|---|---|---|---|
| VM Ansible | API Proxmox | 8006 | HTTPS | Création et démarrage des conteneurs LXC |
| VM Ansible | Conteneurs LXC | 22 | SSH | Installation de Docker, du service et de l'agent Arcane |
| VM Ansible | Yamtrack / Gitea | 8000 / 3000 | HTTP | Vérification que le service répond |
| Agent Arcane (dans chaque LXC) | Serveur Arcane | 3552 | HTTP | Supervision (connexion sortante, aucun port ouvert sur les conteneurs) |
| Conteneurs LXC | Internet | 443 | HTTPS | Dépôt Docker et téléchargement des images |
| Utilisateur | Yamtrack | 8000 | HTTP | Interface web |
| Utilisateur | Gitea | 3000 / 2222 | HTTP / SSH | Interface web / `git clone` en SSH |

### Structure du dépôt
```text
├── 📁 docs                   # Documentation du projet
├── 📁 inventory
│   ├── 📁 group_vars         # Variables globales et par groupe
│   ├── 📁 host_vars          # Variables par hôte
│   └── 📄 hosts.yml
├── 📁 playbooks              # Playbooks qui lancent chacun leur rôle
│   ├── 📄 1-proxmox-lxc.yml
│   ├── 📄 2-docker.yml
│   ├── 📄 3-arcane-agent.yml
│   └── 📄 4-report.yml
├── 📁 reports                # Dossier de stockage des rapports
├── 📁 roles                  # Rôles Ansible
│   ├── 📁 proxmox-lxc        # Crée et configure les conteneurs
│   ├── 📁 docker             # Installe Docker et déploie le service avec docker-compose.yml
│   ├── 📁 arcane-agent       # Installe l'agent Arcane sur chaque conteneur
│   └── 📁 report             # Génère un rapport HTML indiquant si tout s'est bien passé
├── 📁 services               # Fichiers docker-compose de chaque service
├── 📄 ansible.cfg            # Configuration globale d'Ansible
├── 📄 .gitignore
├── 📄 README.md
├── 📄 requirements.yml       # Collections Ansible nécessaires au projet
├── 📄 site.yml               # Playbook principal qui lance tous les rôles
└── 📄 .vault_pass.example    # Modèle du fichier de mot de passe du vault
```

### Fonctionnement du projet
Le projet se lance avec `ansible-playbook site.yml` à la racine du projet, qui exécute les 4 rôles dans l'ordre :
* `proxmox-lxc` : premier rôle, qui crée le ***conteneur LXC***, configure son nom, son mot de passe et son réseau, puis le démarre.
* `docker` : deuxième rôle, qui se connecte au conteneur en SSH pour installer ***Docker*** et déployer le service associé via son fichier ***docker-compose.yml***.
* `arcane-agent` : troisième rôle, qui se connecte à chaque conteneur pour installer l'***agent Arcane***, qui communiquera avec le ***serveur Arcane***.
* `report` : dernier rôle, qui génère un ***rapport*** des conteneurs LXC créés et indique, pour chaque conteneur, si une étape a échoué.

### Prérequis et dépendances
* **VM Ansible** : machine virtuelle sous Debian 13, avec Ansible installé via pipx.
* **VM Ansible** : machine virtuelle sous Debian 13, avec Ansible installé via pipx, et une clé SSH ed25519 dont sa clé publique (`~/.ssh/id_ed25519.pub`) est déposée dans chaque conteneur à sa création, ce qui permet à Ansible de s'y connecter sans mot de passe :
```bash
ssh-keygen -t ed25519
```
* **Proxmox** : création d'un utilisateur et d'un token API dédiés, avec les droits de création et de configuration des conteneurs, et téléchargement du template Debian sur le nœud (`debian-13-standard_13.6-1_amd64.tar.zst`).
* **Serveur Arcane** : version 3.x installée et création d'un jeton d'enrôlement partagé.
* **Configuration** :
    * remplir les fichiers `.example` et retirer leur extension `.example` ;
    * chiffrer le fichier `./inventory/group_vars/all/vault.yml` et placer le mot de passe dans `./.vault_pass`.
* **Collections Ansible** : installation des collections nécessaires, listées dans `./requirements.yml` :
```bash
ansible-galaxy collection install -r requirements.yml
```
* **Bibliothèques Python** : installation des bibliothèques `proxmoxer` et `requests`, nécessaires au module `community.proxmox.proxmox` :
```bash
pipx inject ansible proxmoxer requests
```

### Lancement du projet
* Lancement du projet avec `ansible-playbook site.yml`.
* Le rapport de déploiement est généré dans `./reports`.

### Rapport de déploiement
À la fin de chaque exécution, le rôle `report` génère un rapport HTML dans `./reports` (`rapport_AAAA-MM-JJ_HH-MM-SS.html`). Pour chaque conteneur, il indique l'état de chaque étape :
* **OK** : l'étape s'est bien déroulée ;
* **ÉCHEC** : l'étape a échoué, avec le nom de la tâche et le message d'erreur ;
* **IGNORÉ** : l'étape n'a pas été lancée, car une étape précédente a échoué.

Si au moins un conteneur est en échec, le playbook se termine en erreur, après la génération du rapport.

| Déploiement réussi | Déploiement avec une erreur |
|---|---|
| ![Rapport réussi](docs/rapport-fonctionnel.png) | ![Rapport avec erreur](docs/rapport-erreur.png) |

### Ajouter un nouveau service
Les rôles sont génériques : ajouter un service ne demande aucune modification des rôles ni des playbooks.

1. **Déclarer le conteneur** dans `./inventory/hosts.yml`, dans le groupe `services` :
```yaml
all:
  children:
    services:
      hosts:
        service-1:
        service-2:
        mon-service:
```

2. **Créer ses variables** dans `./inventory/host_vars/mon-service.yml`, en partant d'un des fichiers `.example`. Le `lxc_vmid` et l'adresse `lxc_ip` doivent être uniques, et `lxc_user` doit valoir `root` (seul compte présent à la création du conteneur).

3. **Ajouter le service** dans `./services/mon-service/docker-compose.yml`. Le nom du dossier doit être **identique** au nom de l'hôte dans `hosts.yml`.

4. **(Si le service a des secrets)** :
    * créer un fichier `./services/mon-service/.env.j2` qui utilise des variables du vault, par exemple `PASSWORD={{ vault_mon_service_password }}` ;
    * ajouter ces variables au vault avec `ansible-vault edit inventory/group_vars/all/vault.yml`, et dans `vault.yml.example` pour la documentation.

5. **Relancer le projet** avec `ansible-playbook site.yml`. Les conteneurs existants ne sont pas modifiés (idempotence) : seul le nouveau service est créé, puis il apparaît dans le rapport et dans Arcane.

### Annexes
<details>
<summary><b>Modules Ansible utilisés</b> (cliquer pour afficher)</summary>

**community.proxmox**
- `proxmox`

**community.docker**
- `docker_compose_v2`

**ansible.builtin**
- `apt`
- `command`
- `copy`
- `debug`
- `deb822_repository`
- `fail`
- `file`
- `meta`
- `service`
- `set_fact`
- `setup`
- `template`
- `uri`
- `wait_for`

</details>