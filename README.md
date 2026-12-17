# elk-detection-pack

Pack de détection pour mon lab ELK : règles Sigma, échantillons de logs synthétiques, tests de déclenchement et documentation.

Projet principal du parcours 90 jours (Day 11).

## But

Construire, tester et documenter un pack de règles de détection sur deux sources :

- Windows / Sysmon (index `winlogbeat-*`)
- FortiGate (index `logs-fortinet_fortigate.log-*`)

Chaque règle doit être vérifiable : elle part d'un scénario, elle s'appuie sur un log de mon lab, elle se déclenche pour de vrai dans Kibana, et elle est documentée avec ses faux positifs.

Ce dépôt n'est pas un produit fini. C'est une trace de travail, une règle à la fois.

## Structure

```
elk-detection-pack/
├── README.md
├── rules/                  # règles Sigma + convention de nommage
├── logs/samples/           # logs synthétiques du lab (jamais de données réelles)
├── tests/                  # comment chaque règle est testée
└── docs/
    ├── events-baseline.md  # fréquences de base des événements Windows
    └── Rxx-<eventid>-<slug>.md  # une fiche par règle
```

## Index des règles

À remplir au fur et à mesure : une ligne par règle, mise à jour seulement quand la règle est écrite et testée.

| ID | Nom | Technique ATT&CK | Source de log | Statut |
|----|-----|------------------|---------------|--------|
| R01 |  |  |  |  |
| R02 |  |  |  |  |
| R03 |  |  |  |  |
| R04 |  |  |  |  |
| R05 |  |  |  |  |
| R06 |  |  |  |  |
| R07 |  |  |  |  |
| R08 |  |  |  |  |
| R09 |  |  |  |  |
| R10 |  |  |  |  |

Statuts possibles : `à écrire`, `à tester`, `validée`.

## Méthode de travail

Une règle = un cycle complet, dans cet ordre :

1. **Scénario** : décrire l'attaque en une phrase (qui, sur quelle machine, avec quel effet visible dans les logs).
2. **Source de log** : vérifier dans Kibana Discover que l'événement est bien collecté, noter l'index et les champs exacts.
3. **Baseline** : mesurer la fréquence normale sur 7 jours avant de choisir un seuil (voir `docs/events-baseline.md`).
4. **Règle** : écrire la règle Sigma dans `rules/`, puis la traduire en règle Elastic (ou en requête KQL/EQL) et l'activer.
5. **Test** : provoquer l'activité dans le lab et vérifier que l'alerte se déclenche réellement (voir `tests/`).
6. **Faux positifs** : noter ce qui déclenche la règle à tort, et comment la règle est ajustée.
7. **Doc** : remplir `docs/Rxx-<eventid>-<slug>.md`.
8. **Commit** : un commit par règle, message clair en français.

Une règle sans test de déclenchement reste au statut `à tester`. Elle ne passe pas `validée`.

## Conventions

- IDs de règle : `Rxx` sur deux chiffres (R01, R02, ...).
- Une règle par fichier, nommé `Rxx-<eventid>-<slug>.yml`.
- Commits en français, à l'impératif : `Ajoute R01 détection brute force 4625`.
- Aucun secret, aucun token, aucune donnée réelle dans ce dépôt.

## Limites

Une règle qui se déclenche ne prouve pas qu'il y a eu attaque : c'est un point de départ d'investigation. Ces règles sont écrites pour mon lab, pas pour un SOC en production.
