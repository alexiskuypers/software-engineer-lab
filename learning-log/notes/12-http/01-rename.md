# `requests`

## Rôle du concept

`requests` permet d’appeler une API externe depuis Python.

Il sert à envoyer une requête HTTP, recevoir une réponse, vérifier le statut et convertir les données reçues en structure Python.

## Exemples

Appel simple :

```python
import requests

response = requests.get(
    "https://api.example.com/customers/123",
    timeout=5,
)

response.raise_for_status()

data = response.json()
```

Avec paramètres :

```python
response = requests.get(
    "https://api.example.com/invoices",
    params={"status": "paid"},
    timeout=5,
)
```

## Erreur typique

Faire un appel API sans timeout.

```python
response = requests.get(url)
```

Si l’API ne répond pas, le programme peut rester bloqué.

Autres erreurs fréquentes :

* oublier de vérifier le code HTTP ;
* supposer que la réponse est toujours du JSON valide ;
* mélanger appel réseau et logique métier ;
* ne pas gérer les erreurs réseau ;
* utiliser directement la réponse brute partout dans le code.

## Règle à retenir

Un appel API sérieux doit toujours prévoir :

* une URL claire ;
* un timeout ;
* une vérification du statut HTTP ;
* une gestion des erreurs attendues ;
* une transformation de la réponse en donnée métier.

```python
try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()
except requests.Timeout:
    raise ExternalApiError("API request timed out")
except requests.HTTPError as error:
    raise ExternalApiError(f"API returned an error: {error}") from error
```

## Utilité en projet

Dans `data-contract-cli`, `requests` n’est pas nécessaire pour la V1.

Mais dans une version plus avancée, il pourrait servir à :

* vérifier une donnée dans une API externe ;
* enrichir une ligne CSV ;
* comparer une valeur locale avec une source distante ;
* synchroniser un statut ;
* récupérer des informations complémentaires.

Exemple :

```text
CSV local → customer_id
API externe → informations client
résultat → ligne enrichie ou erreur contrôlée
```

L’appel API doit rester isolé dans une fonction dédiée pour ne pas mélanger réseau, validation CSV et logique métier.
