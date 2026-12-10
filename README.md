# Calendrier

Application de calendrier auto-hébergée en français (Canada), avec un backend Django, une interface React et une base PostgreSQL. `Calendrier` est la référence pour les événements. Il reçoit les anniversaires de `Contact` et fournit les occurrences à `Dashboard`.

## Documentation

- [Vue d’ensemble du projet](docs/VUE_D_ENSEMBLE_PROJET.md) : architecture, modèle de données et contrats avec `Contact` et `Dashboard`.
- [Spécification](docs/specification.md) : comportements fonctionnels vérifiés dans le code et les tests.
- [Guide de développement](README_DEV.md) : initialisation locale, environnements et commandes d’exploitation.
- [Invariants](INVARIANTS.md) : contrat technique prioritaire du dépôt.

Les invariants fixent les règles obligatoires du projet; la vue d’ensemble explique ses composants et la spécification décrit les comportements fonctionnels.

## Capacités principales

- calendriers et événements isolés par utilisateur;
- calendrier système `Anniversaires` et récurrence annuelle des anniversaires synchronisés depuis `Contact`;
- exposition au `Dashboard` d’occurrences projetées dans une fenêtre demandée;
- association d’un événement à un contact lu depuis `Contact`;
- import d’événements au format `.ics` dans un calendrier appartenant à l’utilisateur;
- saisie séparée de la date et de l’heure au format 24 heures (`HH:MM`).

## Démarrage en développement

Suivre le [guide de développement](README_DEV.md#démarrage-rapide) pour préparer l’environnement et lancer `make init`. Utiliser les commandes du Makefile et les procédures déjà prévues par le projet.
