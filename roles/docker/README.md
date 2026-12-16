# Rôle `docker`

Installe Docker dans le conteneur LXC, puis déploie le service avec le fichier `docker-compose.yml` du service.

## Prérequis
- Collection `community.docker` version 3.6.0 ou plus (voir `requirements.yml`)
- Le conteneur créé par le rôle `proxmox-lxc` (`step_lxc` à `OK`)
- Un dossier `services/<hôte>/` contenant au moins un `docker-compose.yml` ; son nom doit être identique au nom de l'hôte dans `hosts.yml`

## Fonctionnement
1. Si le conteneur LXC n'a pas été créé correctement, l'étape est marquée `IGNORÉ` et le conteneur est passé
2. Collecte des facts (version de Debian)
3. Ajout du dépôt officiel Docker et installation de Docker et du plugin compose
4. Démarrage de Docker et activation au démarrage
5. Copie du `docker-compose.yml` dans `/opt/<hôte>/`
6. Génération du fichier `.env` à partir de `services/<hôte>/.env.j2`, s'il existe (secrets issus du vault)
7. Lancement du service avec `docker compose`
8. Vérification que le service répond en HTTP sur `service_port`, si la variable est définie

## Variables utilisées

| Variable | Définie dans | Description |
|---|---|---|
| `lxc_ip` | `host_vars/<hôte>.yml` | Adresse du conteneur, pour la vérification HTTP |
| `service_port` | `host_vars/<hôte>.yml` | Port HTTP du service (facultatif) |
| `vault_*` | `group_vars/all/vault.yml` (chiffré) | Secrets utilisés dans les `.env.j2` |

## Résultat
Le rôle enregistre la variable `step_docker`, lue par le rôle `arcane-agent` et par le rapport :
- `status: OK`, avec l'URL du service ;
- `status: ÉCHEC`, avec le nom de la tâche et le message d'erreur ;
- `status: IGNORÉ` si le conteneur LXC n'était pas prêt.

Les données des services sont stockées dans des volumes Docker nommés : elles sont conservées à chaque relance du projet.