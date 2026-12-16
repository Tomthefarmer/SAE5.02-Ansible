# Rôle `proxmox-lxc`

Crée, configure et démarre un conteneur LXC sur Proxmox via l'API, pour chaque hôte du groupe `services`.

## Prérequis
- Collection `community.proxmox` (voir `requirements.yml`)
- Bibliothèques Python `proxmoxer` et `requests` sur la VM Ansible (`pipx inject ansible proxmoxer requests`)
- Un utilisateur et un token API Proxmox avec les droits de création des conteneurs
- Le template Debian 13 téléchargé sur le nœud cible (`debian-13-standard_13.6-1_amd64.tar.zst`)
- Une clé SSH sur la VM Ansible (`ssh-keygen -t ed25519`)

## Fonctionnement
1. Création du conteneur via l'API Proxmox : conteneur non privilégié, option `nesting=1` pour Docker, réseau, mot de passe root et clé SSH publique
2. Démarrage du conteneur
3. Attente de la disponibilité du SSH (port 22)
4. Désactivation de l'IPv6 dans le conteneur

Les étapes 1 à 3 s'exécutent depuis la VM Ansible (`delegate_to: localhost`), l'étape 4 en SSH dans le conteneur.

## Variables utilisées

| Variable | Définie dans | Description |
|---|---|---|
| `proxmox_api_host`, `proxmox_api_user`, `proxmox_api_token_id` | `group_vars/all/vars.yml` | Accès à l'API Proxmox |
| `proxmox_api_token_secret` | `group_vars/all/vault.yml` (chiffré) | Secret du token API |
| `lxc_template`, `lxc_bridge`, `lxc_gateway`, `lxc_netmask` | `group_vars/all/vars.yml` | Template et réseau communs |
| `lxc_root_password` | `group_vars/all/vault.yml` (chiffré) | Mot de passe root des conteneurs |
| `ssh_pubkey_file` | `group_vars/all/vars.yml` | Chemin de la clé publique déposée dans le conteneur |
| `lxc_hostname`, `lxc_ip`, `lxc_vmid`, `lxc_node` | `host_vars/<hôte>.yml` | Identité du conteneur |
| `lxc_storage`, `lxc_disk_size`, `lxc_cores`, `lxc_memory` | `host_vars/<hôte>.yml` | Ressources du conteneur |
| `lxc_description` | `host_vars/<hôte>.yml` | Note affichée dans Proxmox |

## Résultat
Le rôle enregistre la variable `step_lxc`, lue par les rôles suivants et par le rapport :
- `status: OK` si toutes les étapes ont réussi ;
- `status: ÉCHEC`, avec le nom de la tâche et le message d'erreur, sinon.