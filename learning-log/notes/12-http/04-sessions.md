# Sessions

## Rôle du concept

Une session HTTP permet de réutiliser une configuration et certaines connexions entre plusieurs appels API.

Elle est utile quand le programme doit appeler plusieurs fois la même API.

## Exemples

```python
import requests

session = requests.Session()

response = session.get(
    "https://api.example.com/customers",
    timeout=5,
)
```

Avec configuration commune :

```python
session = requests.Session()
session.headers.update({"Authorization": "Bearer token"})

response = session.get(url, timeout=5)
```

## Erreur typique

Créer un nouvel appel isolé partout dans le code.

```python
requests.get(url_1, timeout=5)
requests.get(url_2, timeout=5)
requests.get(url_3, timeout=5)
```

Cela peut dupliquer la configuration, rendre le code moins clair et compliquer la gestion des headers, tokens ou paramètres communs.

## Règle à retenir

Utiliser une session quand plusieurs appels partagent le même contexte.

Exemples :

* même API ;
* mêmes headers ;
* même authentification ;
* plusieurs appels dans un même traitement ;
* besoin de réutiliser une configuration commune.

Un appel isolé peut rester un simple `requests.get()`.

## Utilité en projet

Dans une future version de `data-contract-cli`, une session pourrait servir si l’outil enrichit plusieurs lignes CSV via une API externe.

Exemple :

```text
100 lignes CSV → 100 appels vers la même API → session HTTP réutilisée
```

Cela permet de centraliser :

* les headers ;
* l’authentification ;
* les timeouts ;
* la configuration réseau ;
* la gestion des erreurs API.

La session doit rester dans la couche réseau, pas dans la logique métier de validation CSV.
