# Exceptions réseau

## Rôle du concept

Les exceptions réseau permettent de gérer les erreurs qui peuvent arriver pendant un appel API externe.

Un appel réseau peut échouer même si ton code est correct : API indisponible, timeout, problème de connexion, réponse invalide ou erreur HTTP.

## Exemples

```python
import requests

try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()
except requests.Timeout:
    raise ExternalApiError(f"API timeout: {url}")
except requests.ConnectionError:
    raise ExternalApiError(f"Unable to connect to API: {url}")
except requests.HTTPError as error:
    raise ExternalApiError(f"API returned an HTTP error: {error}") from error
except requests.RequestException as error:
    raise ExternalApiError(f"API request failed: {error}") from error
```

## Erreur typique

Supposer que l’appel réseau va toujours réussir.

```python
response = requests.get(url, timeout=5)
data = response.json()
```

Ce code ne gère pas :

* API lente ;
* connexion impossible ;
* erreur HTTP ;
* réponse invalide ;
* problème réseau temporaire.

## Règle à retenir

Un appel API sérieux doit gérer les erreurs réseau attendues.

À couvrir en priorité :

* `requests.Timeout` ;
* `requests.ConnectionError` ;
* `requests.HTTPError` ;
* `requests.RequestException`.

`RequestException` peut servir de filet général pour les erreurs `requests`, mais il ne doit pas masquer les cas importants comme le timeout ou la connexion impossible.

## Utilité en projet

Dans une future version de `data-contract-cli`, les exceptions réseau seraient utiles si l’outil enrichit des lignes CSV via une API externe.

Exemple :

```text
customer_id dans le CSV → appel API externe → réponse ou erreur contrôlée
```

Si l’API échoue, l’outil doit produire une erreur claire, par exemple :

```text
External API error at row 12: unable to verify customer_id='C-123'
```

L’objectif est d’éviter qu’un problème réseau bloque ou casse tout le traitement sans explication.
