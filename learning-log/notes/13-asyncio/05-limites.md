# Limites de l’asynchrone

## Rôle du concept

L’asynchrone ne rend pas automatiquement le code plus rapide.

Il est utile pour attendre des opérations I/O, mais il ne transforme pas du code bloquant en code non bloquant par magie.

Si une fonction bloque réellement le thread, elle bloque aussi l’event loop.

## Exemples

Mauvais exemple dans une fonction `async` :

```python id="3cem05"
async def fetch_data(url: str):
    response = requests.get(url)  # appel bloquant
    return response.json()
```

Même si la fonction est `async`, `requests.get()` reste bloquant.

Meilleur principe :

```python id="z1yq36"
async def fetch_data(url: str):
    response = await async_client.get(url)
    return response.json()
```

Ici, la bibliothèque utilisée doit elle-même être compatible avec l’asynchrone.

## Erreur typique

Ajouter `async` devant une fonction en pensant que cela suffit.

```python id="h5aix3"
async def process_csv(rows):
    for row in rows:
        validate_row(row)
```

Si le traitement est local, synchrone et CPU-bound, `async` n’apporte pas de bénéfice.

## Règle à retenir

`async` est utile quand le programme attend une opération externe.

```text id="rdpa2o"
async utile → attente réseau, API, DB, I/O compatible async
async inutile → calcul local, boucle CPU, code bloquant classique
```

Pour que l’asynchrone fonctionne vraiment, toute la chaîne d’appel doit être compatible async.

## Utilité en projet

Dans `data-contract-cli`, il ne faut pas utiliser `async` pour la V1.

Le projet fait surtout :

* lecture de fichiers locaux ;
* validation de lignes CSV ;
* transformation de valeurs ;
* écriture de rapports.

Un code synchrone simple sera plus clair et plus robuste.

L’asynchrone deviendra utile plus tard seulement si le projet ajoute :

* API FastAPI ;
* appels API externes ;
* plusieurs opérations I/O concurrentes ;
* traitement de jobs côté serveur.

Règle pratique : ne pas utiliser `async` pour impressionner. L’utiliser uniquement quand il résout un vrai problème d’attente I/O.
