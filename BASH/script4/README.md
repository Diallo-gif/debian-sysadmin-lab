# Script 04 – Sauvegarde automatique

## Objectif

Automatiser la sauvegarde des données du serveur Debian afin de limiter les risques de perte de données.

## Fonctionnement

Création d'une archive compressée et horodatée avec `tar`, puis vérification du code de retour pour signaler la réussite ou l'échec de la sauvegarde.

- Source : `/opt/nexatech/data/`
- Destination : `/opt/nexatech/backups/`

## Compétences mobilisées

- Variables et concaténation.
- Horodatage avec `date`.
- Archivage et compression avec `tar`.
- Conditions `if/else` et gestion des codes de retour `$?`.

## Tests réalisés

- Création réussie d'une archive.
- Simulation d'un échec avec un répertoire source inexistant.
- Vérification des messages de réussite et d'échec.

## Améliorations possibles

Gestion des codes de sortie, nettoyage des archives invalides, journalisation, tests de restauration et planification avec Cron.

## Utilisation en production

Automatisation des sauvegardes et protection des données contre les risques de perte.
