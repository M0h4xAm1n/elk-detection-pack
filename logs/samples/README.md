# logs/samples/

Échantillons de logs utilisés pour tester les règles.

## Règle absolue

Seulement des logs **synthétiques**, produits par mon lab :

- machines du lab uniquement (VM Windows, FortiGate du lab) ;
- aucune donnée réelle : pas de logs d'entreprise, pas d'IP publique d'un tiers, pas d'utilisateur réel hors lab, pas d'identifiant, pas de secret ;
- avant de coller un extrait, le relire : une IP publique, un nom de domaine interne ou un nom d'utilisateur suffisent à sortir du cadre.

En cas de doute, remplacer les valeurs sensibles par des valeurs de lab neutres : `10.0.0.x`, `LAB-WIN01`, `labuser`.

## Convention de nommage

```
<source>_<scenario>_<AAAA-MM-JJ>.log
```

- `<source>` : `winlogbeat`, `sysmon`, `fortigate`
- `<scenario>` : nom court du scénario testé (ex. `bruteforce-4625`)
- `<AAAA-MM-JJ>` : date de la capture

Exemples : `winlogbeat_bruteforce-4625_2026-12-17.log`, `fortigate_deny-spike_2026-12-17.log`

## Format

Un fichier = un scénario. JSON une ligne par événement quand c'est possible, pour pouvoir le réinjecter. En tête de fichier, un commentaire `#` avec le scénario, la machine source et le résultat attendu.
