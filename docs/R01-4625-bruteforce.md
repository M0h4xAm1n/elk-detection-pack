# R01 - Brute force sur échecs de connexion (4625)

Statut : **à écrire**
Fichier de règle : `rules/R01-4625-bruteforce.yml`
Technique ATT&CK : T1110 - Brute Force

## 1. Scénario

Un attaquant essaie plusieurs mots de passe en peu de temps. Côté Windows, chaque échec produit un événement Security 4625. Ce qui distingue l'attaque du bruit normal, c'est le **nombre d'échecs sur une fenêtre courte pour une même cible**.

À trancher avant d'écrire la règle :

- Cible : un compte précis, ou plusieurs comptes (password spray) ?
- Source : locale (logon type 2) ou réseau (logon type 3) ?
- Fenêtre : à choisir à partir de la baseline.

## 2. Source de log

| Élément | Valeur |
|---------|--------|
| Index | `winlogbeat-*` |
| Canal | Security |
| Code | 4625 |
| Champs utiles | `winlog.event_data.TargetUserName`, `winlog.event_data.LogonType`, `winlog.event_data.IpAddress`, `host.name`, `@timestamp` |
| Collecte vérifiée le | à remplir |

## 3. Baseline et seuil

- Fréquence normale de 4625 sur 7 jours : à mesurer dans Kibana (voir `docs/events-baseline.md`)
- Fréquence maximale légitime par heure : à mesurer dans Kibana
- Seuil retenu : à définir
- Fenêtre du seuil : à définir
- Justification du seuil : à écrire (pourquoi ce chiffre et pas un autre)

## 4. Règle

Logique : compter les 4625 par `TargetUserName` (et/ou par `IpAddress`) sur la fenêtre choisie, alerter au-delà du seuil.

Requête utilisée dans Kibana / Elastic :

```
<à remplir>
```

## 5. Faux positifs

À remplir après le premier test. Cas à vérifier :

- mot de passe expiré ou changé sur un service ou une tâche planifiée ;
- session RDP qui se reconnecte avec un mot de passe stocké obsolète ;
- outil d'administration ou de sauvegarde avec un compte mal configuré ;
- utilisateur qui tape son mot de passe plusieurs fois de suite.

## 6. Test de déclenchement

| Étape | À remplir |
|-------|-----------|
| Action provoquée | |
| Heure | |
| Alerte déclenchée ? | oui / non |
| ID de l'alerte ou capture | |
| Faux positifs observés pendant le test | |

Critère de passage en `stable` : alerte déclenchée sur l'action provoquée, aucune alerte sur la période de contrôle, faux positifs documentés.

## 7. Suite

- Mettre à jour la ligne R01 du tableau dans le `README.md`.
- Commit : `Ajoute R01 détection brute force 4625`.
