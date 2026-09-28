# Erreurs async

## Rôle du concept

Les erreurs async sont les exceptions qui apparaissent dans du code asynchrone.

Elles peuvent se produire :

* dans la fonction appelée avec `await` ;
* dans une tâche lancée en concurrence ;
* au moment où on attend le résultat de la tâche.

Le point important est de savoir **où l’erreur remonte**.

## Exemples

Erreur dans une fonction attendue :

```python
async def fetch_customer(customer_id: str) -> dict:
    response = await client.get(f"/customers/{customer_id}")
    response.raise_for_status()
    return response.json()


customer = await fetch_customer("C-123")
```

Si `fetch_customer()` échoue, l’erreur remonte au niveau du `await`.

Avec plusieurs tâches :

```python
results = await asyncio.gather(
    fetch_customer("C-001"),
    fetch_customer("C-002"),
    fetch_customer("C-003"),
)
```

Si une tâche échoue, `asyncio.gather()` peut faire remonter l’exception.

## Erreur typique

Lancer une tâche sans jamais gérer son résultat.

```python
asyncio.create_task(fetch_customer("C-123"))
```

Si la tâche échoue, l’erreur peut être moins visible ou plus difficile à relier au traitement principal.

Autres erreurs fréquentes :

* oublier `await` ;
* ne pas gérer les erreurs dans `gather()` ;
* croire qu’une exception async disparaît ;
* lancer trop de tâches sans suivi ;
* ne pas savoir quelle ligne ou quelle donnée a causé l’échec.

## Règle à retenir

Une erreur async remonte là où le résultat est attendu.

```text
await fonction_async → l’erreur remonte ici
await gather(...) → une erreur de tâche peut remonter ici
```

Une tâche concurrente doit être suivie, attendue et reliée à un contexte clair.

## Utilité en projet

Dans `data-contract-cli`, les erreurs async ne sont pas nécessaires pour la V1.

Mais dans une version future avec appels API concurrents, il faudra savoir quelle ligne CSV a échoué.

Exemple :

```text
row=12 customer_id='C-123' → API timeout
```

L’objectif est de transformer une erreur async en erreur exploitable, sans perdre le lien avec la ligne ou l’opération concernée.
