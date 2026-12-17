# tests/

Chaque règle est testée en déclenchant réellement l'activité, pas seulement en relisant la requête.

## Ce que contient un test

Pour chaque règle, une fiche dans `docs/Rxx-<eventid>-<slug>.md` avec :

1. **Scénario** : l'action exécutée dans le lab pour produire le log (ex. 5 échecs de connexion en moins de 2 minutes sur LAB-WIN01).
2. **Déclencheur réel** : la commande ou l'action exacte, et l'heure.
3. **Résultat attendu** : l'alerte apparaît dans Kibana / Elastic Security avec le bon `event.code`, la bonne machine et le bon utilisateur.
4. **Résultat observé** : ce qui s'est réellement passé (ID de l'alerte ou capture).
5. **Faux positifs vus pendant le test** : ce qui a déclenché sans être l'attaque.

## Règle de passage

Une règle passe au statut `stable` seulement si :

- l'alerte s'est déclenchée sur l'activité provoquée ;
- l'alerte ne s'est pas déclenchée pendant une période de contrôle sans l'activité ;
- les faux positifs observés sont écrits dans la fiche.

## Rappel

Les tests se font sur les machines du lab, avec des comptes du lab. Aucune action sur un système qui ne m'appartient pas.
