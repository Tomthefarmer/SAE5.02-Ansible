# Rôle `report`

Génère un rapport HTML de déploiement qui indique, pour chaque conteneur, l'état de chaque étape.

## Prérequis
- Être lancé dans la même exécution que les autres rôles (`ansible-playbook site.yml`) : il lit les résultats `step_lxc`, `step_docker` et `step_arcane` enregistrés par les rôles précédents

## Fonctionnement
1. Recherche des conteneurs dont au moins une étape n'est pas `OK`
2. Génération du rapport à partir du template `templates/rapport.html.j2`, dans `reports/rapport_AAAA-MM-JJ_HH-MM-SS.html`
3. Affichage du chemin du rapport
4. Si au moins un conteneur est en échec, le playbook se termine en erreur, après la génération du rapport

Le rôle s'exécute sur la VM Ansible (`hosts: localhost`).

## Contenu du rapport
- Nombre de conteneurs, de déploiements réussis et d'échecs
- Pour chaque conteneur : nœud, VMID, IP, lien vers le service et état de chaque étape
- Pour chaque étape en échec : la tâche et le message d'erreur

| Statut | Signification |
|---|---|
| `OK` | L'étape s'est bien déroulée |
| `ÉCHEC` | L'étape a échoué |
| `IGNORÉ` | L'étape n'a pas été lancée, car une étape précédente a échoué |
| `NON EXÉCUTÉ` | Aucun résultat (par exemple, rôle lancé seul ou hôte injoignable) |

## Variables

| Variable | Définie dans | Description |
|---|---|---|
| `report_dir` | `defaults/main.yml` | Dossier de destination des rapports (par défaut `reports/` à la racine du projet) |