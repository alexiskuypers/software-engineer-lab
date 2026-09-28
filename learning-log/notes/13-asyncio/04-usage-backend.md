# Cas d’usage backend

## Rôle du concept

FastAPI utilise souvent l’asynchrone parce qu’une API backend passe beaucoup de temps à attendre des opérations I/O.

Exemples :

* attendre une réponse de base de données ;
* appeler une API externe ;
* lire ou écrire un fichier ;
* attendre une réponse réseau ;
* traiter plusieurs requêtes utilisateurs en même temps.

Pendant qu’une requête attend, le serveur peut continuer à gérer d’autres requêtes.

## Exemples

Endpoint asynchrone :

```python
@app.get("/customers/{customer_id}")
async def get_customer(customer_id: str):
    customer = await fetch_customer(customer_id)
    return customer
```

Ici, l’endpoint attend une opération externe sans bloquer inutilement le serveur.

## Erreur typique

Croire que tous les endpoints doivent être `async`.

```python
@app.get("/total")
async def calculate_total():
    return sum(range(1_000_000))
```

Ce code fait du calcul CPU local.
`async` n’apporte pas de bénéfice réel ici.

Autre erreur : mettre du code bloquant dans une fonction `async`.

```python
@app.get("/data")
async def get_data():
    response = requests.get(url)  # bloquant
    return response.json()
```

Dans un endpoint `async`, il faut éviter les bibliothèques bloquantes ou les isoler correctement.

## Règle à retenir

FastAPI utilise l’asynchrone surtout pour mieux gérer l’attente réseau et I/O.

```text
I/O externe → async utile
calcul local simple → async inutile
code bloquant dans async → danger
```

L’asynchrone améliore surtout la capacité du serveur à gérer plusieurs requêtes en attente.

## Utilité en projet

Dans `data-contract-cli`, l’asynchrone n’est pas nécessaire en V1.

Mais plus tard, avec FastAPI, il
