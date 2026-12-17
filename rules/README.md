# rules/

Une règle par fichier, au format Sigma.

## Convention de nommage

```
Rxx-<eventid>-<slug>.yml
```

- `Rxx` : numéro de la règle, sur deux chiffres (R01, R02, ...).
- `<eventid>` : identifiant de l'événement Windows (4625, 7045, 1102, ...) ou, pour une source réseau, le nom court de la source (ex. `fortigate-deny`).
- `<slug>` : nom court en minuscules, sans accents ni espaces, séparé par des tirets (ex. `bruteforce`, `new-service`).

Exemples de noms valides : `R01-4625-bruteforce.yml`, `R06-7045-new-service.yml`, `R10-fortigate-deny-spike.yml`.

## Contenu attendu

Chaque règle contient au minimum : `title`, `id`, `status`, `description`, `logsource`, `detection`, `falsepositives`, `level`, et un tag ATT&CK (`attack.tXXXX`).

Le champ `id` est un UUID : en générer un nouveau par règle, par exemple avec `python -c "import uuid;print(uuid.uuid4())"`.

## Modèle

`_template.yml` est un squelette commenté avec des placeholders. Le copier, le renommer selon la convention, puis remplir chaque placeholder.

## Statuts

- `experimental` : règle écrite, pas encore testée.
- `test` : règle en cours de validation.
- `stable` : règle testée, déclenchement vérifié, faux positifs connus documentés.
