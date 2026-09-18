# Timeouts

## Rôle du concept

Un timeout limite le temps maximum pendant lequel le programme attend une réponse réseau.

Il évite qu’un appel API bloque indéfiniment tout le traitement.

## Exemples

```python id="yw9ir2"
import requests

response = requests.get(
    "https://api.example.com/customers/123",
    timeout=5,
)
```

Avec gestion d’erreur :

```python id="o1dh7b"
try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()
except requests.Timeout:
    raise ExternalApiError(f"API timeout: {url}")
```

## Erreur typique

Faire un appel réseau sans timeout.

```python id="mqx8fz"
response = requests.get(url)
```

Si l’API ne répond pas, le programme peut rester bloqué sans fin.

## Règle à retenir

Aucun appel réseau ne doit partir sans timeout.

```text id="3q4vte"
appel API = timeout obligatoire
```

Le timeout doit être assez court pour protéger le programme, mais assez long pour laisser l’API répondre normalement.

## Utilité en projet

Dans `data-contract-cli`, les timeouts ne sont pas nécessaires en V1 si le projet reste local.

Mais dans une version avec enrichissement API, ils seront obligatoires pour éviter qu’une API externe bloque toute la validation du CSV.

Exemple :

```text id="jzpq4l"
ligne CSV → appel API externe → timeout → erreur contrôlée sur la ligne
```

Une API lente ou indisponible doit produire une erreur claire, pas bloquer tout le traitement.
