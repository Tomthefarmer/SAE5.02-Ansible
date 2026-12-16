# Rôle `arcane-agent`

Installe l'agent Arcane dans chaque conteneur, pour le superviser depuis le serveur Arcane.

## Prérequis
- Collection `community.docker` (voir `requirements.yml`)
- Docker installé par le rôle `docker` (`step_docker` à `OK`)
- Un serveur Arcane en version 3.x et un jeton d'enrôlement partagé

## Fonctionnement
1. Si Docker ou le service n'a pas été déployé correctement, l'étape est marquée `IGNORÉ` et le conteneur est passé
2. Création du dossier `/opt/arcane-agent/`
3. Génération du `docker-compose.yml` de l'agent à partir du template `templates/docker-compose.yml.j2` (droits `0600`, car il contient le jeton)
4. Lancement de l'agent avec `docker compose`
5. Attente de l'état `healthy` de l'agent (jusqu'à 1 minute)

L'agent se connecte lui-même au serveur Arcane : aucun port n'est ouvert sur le conteneur.
Au premier démarrage, il échange le jeton d'enrôlement contre sa propre clé, conservée dans le volume `arcane-data`. Relancer le projet ne crée donc pas d'agent en double.

## Variables utilisées

| Variable | Définie dans | Description |
|---|---|---|
| `arcane_manager_url` | `group_vars/all/vars.yml` | URL du serveur Arcane |
| `arcane_enrollment_token` | `group_vars/all/vault.yml` (chiffré) | Jeton d'enrôlement partagé |

## Résultat
Le rôle enregistre la variable `step_arcane`, lue par le rapport :
- `status: OK` si l'agent est en bonne santé ;
- `status: ÉCHEC`, avec le nom de la tâche et le message d'erreur ;
- `status: IGNORÉ` si Docker n'était pas prêt.

## Limite
L'état `healthy` indique que l'agent fonctionne dans le conteneur, mais pas qu'il est connecté au serveur. La connexion se vérifie dans l'interface Arcane.