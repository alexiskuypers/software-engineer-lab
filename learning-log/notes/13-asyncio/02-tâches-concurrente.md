# Tâches concurrentes

## Rôle du concept

Les tâches concurrentes permettent de lancer plusieurs opérations d’attente en même temps.

Elles sont utiles quand le programme doit faire plusieurs opérations I/O indépendantes, comme plusieurs appels API.

Le but est d’éviter d’attendre chaque opération une par une.

## Exemples

Sans concurrence :

```python
result_1 = await fetch_customer("C-001")
result_2 = await fetch_customer("C-002")
result_3 = await fetch_customer("C-003")
```

Ici, chaque appel attend la fin du précédent.

Avec concurrence :

```python
import asyncio

results = await asyncio.gather(
    fetch_customer("C-001"),
    fetch_customer("C-002"),
    fetch_customer("C-003"),
)
```

Les appels sont lancés ensemble, puis le programme attend les résultats.

## Erreur typique

Utiliser des tâches concurrentes pour du calcul simple.

```python
asyncio.gather(
    calculate_total(items),
    calculate_average(items),
)
```

Si les fonctions ne font pas d’I/O asynchrone, la concurrence n’apporte pas grand-chose.

Autres erreurs fréquentes :

* lancer trop de tâches en même temps ;
* oublier de gérer les erreurs ;
* croire que concurrence = parallélisme CPU ;
* utiliser `asyncio.gather()` sans comprendre ce qui se passe si une tâche échoue.

## Règle à retenir

La concurrence est utile quand plusieurs opérations attendent une ressource externe.

```text
plusieurs appels API indépendants → concurrence utile
calcul local simple → concurrence inutile
```

Une tâche concurrente doit rester contrôlée : il faut limiter le nombre d’appels, gérer les erreurs et éviter de surcharger une API externe.

## Utilité en projet

Dans `data-contract-cli`, les tâches concurrentes ne sont pas nécessaires pour la V1.

Mais elles pourraient être utiles dans une version future si chaque ligne CSV doit être enrichie via une API externe.

Exemple :

```text
100 lignes CSV → plusieurs appels API → tâches concurrentes contrôlées
```

L’objectif serait d’accélérer les appels réseau sans bloquer tout le traitement.

Pour la V1, il vaut mieux garder un traitement synchrone simple, lisible et robuste.
