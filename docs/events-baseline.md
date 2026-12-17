# Baseline des événements Windows

Mesures de fréquence sur 7 jours dans Kibana, index `winlogbeat-*`.

**Toutes les valeurs sont à mesurer, pas à estimer.** Tant qu'une ligne contient « à mesurer dans Kibana », la règle qui en dépend ne peut pas avoir de seuil sérieux.

## Méthode de mesure

1. Kibana → Discover → index `winlogbeat-*`.
2. Filtrer `event.code: <code>` et la période sur les 7 derniers jours.
3. Noter le nombre total d'événements.
4. Regarder la répartition par machine (`host.name`) puis par utilisateur quand le code en contient un.
5. Noter la fréquence maximale par heure : c'est elle qui donne l'ordre de grandeur du seuil.

## Tableau

| Code | Canal | Provider | Signification | Fréquence 7 jours | Machines concernées | Seuil candidat | Notes |
|------|-------|----------|---------------|-------------------|---------------------|----------------|-------|
| 7040 | System | Service Control Manager | Changement du type de démarrage d'un service | à mesurer dans Kibana | à mesurer dans Kibana | à définir après mesure | Transition automatique → désactivé = à investiguer |
| 7045 | System | Service Control Manager | Nouveau service installé | à mesurer dans Kibana | à mesurer dans Kibana | à définir après mesure | Nom de service inconnu = priorité |
| 4624 | Security | Microsoft-Windows-Security-Auditing | Connexion réussie | à mesurer dans Kibana | à mesurer dans Kibana | à définir après mesure | Séparer par logon type (2, 3, 10) |
| 4625 | Security | Microsoft-Windows-Security-Auditing | Échec de connexion | à mesurer dans Kibana | à mesurer dans Kibana | à définir après mesure | Base de la règle R01 |
| 1102 | Security | Microsoft-Windows-Security-Auditing | Journal d'audit effacé | à mesurer dans Kibana | à mesurer dans Kibana | à définir après mesure | Attendu : 0 hors maintenance |

## Observations

À remplir avec ce qui est réellement vu pendant la mesure : valeurs qui changent, machines qui sortent du lot, événements rares.

- 7040 :
- 7045 :
- 4624 :
- 4625 :
- 1102 :

## Prochaine étape

Quand le tableau est rempli, ouvrir `docs/R01-4625-bruteforce.md` et choisir le seuil de la première règle à partir de la fréquence réelle.
