# Status codes

## Rôle du concept

Les status codes HTTP indiquent si un appel API a réussi ou échoué.

Ils permettent de distinguer :

* succès ;
* erreur côté client ;
* erreur côté serveur.

Le programme ne doit pas supposer qu’une API répond toujours correctement.

## Exemples

```python
import requests

response = requests.get(url, timeout=5)

if response.status_code == 200:
    data = response.json()
elif response.status_code == 404:
    raise ExternalApiError("Resource not found")
elif response.status_code >= 500:
    raise ExternalApiError("External API server error")
```

Avec `raise_for_status()` :

```python
try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()
except requests.HTTPError as error:
    raise ExternalApiError(f"API returned an HTTP error: {error}") from error
```

## Erreur typique

Lire directement la réponse sans vérifier le status code.

```python
response = requests.get(url, timeout=5)
data = response.json()
```

Si l’API retourne une erreur, le programme peut traiter une réponse invalide comme si elle était correcte.

## Règle à retenir

Toujours vérifier le résultat HTTP avant d’utiliser les données.

Repères simples :

* `2xx` → succès ;
* `4xx` → erreur côté client ou requête invalide ;
* `5xx` → erreur côté serveur ou API externe indisponible.

Tous les échecs ne doivent pas être traités de la même manière.

## Utilité en projet

Dans une future version de `data-contract-cli`, les status codes seraient utiles si l’outil appelle une API externe.

Exemples :

* `200` → donnée récupérée correctement ;
* `404` → identifiant inexistant ;
* `429` → trop de requêtes ;
* `500` → problème côté API externe.

L’objectif est de transformer une réponse HTTP en erreur métier claire.

Exemple :

```text
API error: customer_id='C-123' not found
```

Au lieu de laisser une erreur réseau ou JSON confuse remonter jusqu’à l’utilisateur.
