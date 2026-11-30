# Script 02 – Vérification du disque

## Objectif

Automatiser la surveillance de l'espace disque afin d'anticiper les risques de saturation du serveur.

## Fonctionnement

Récupération du pourcentage d'utilisation du disque avec `df` et `awk`, puis affichage d'une alerte selon les seuils définis : 70 %, 80 % et 90 %.

## Compétences mobilisées

- Variables et substitution de commandes.
- Filtrage des données avec `awk`.
- Conditions `if`, `elif` et `else`.
- Comparaisons numériques.

## Résultat du test

Utilisation du disque : 36 % — SEUIL NORMAL.

## Améliorations possibles

Journalisation, notifications automatiques et planification avec Cron.

## Utilisation en production

Surveillance du stockage et prévention des incidents liés à la saturation du disque.
