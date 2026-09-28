# Sortie standard

## Rôle du concept

La sortie standard permet de récupérer ce qu’une commande externe écrit dans le terminal.

Avec `subprocess`, on peut capturer :

* `stdout` : la sortie normale de la commande ;
* `stderr` : les messages d’erreur ou de diagnostic.

Cela permet à Python d’analyser le résultat au lieu de simplement l’afficher.

## Exemples

```python
import subprocess

result = subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True,
)

print(result.stdout)
print(result.stderr)
```

Autre exemple :

```python
result = subprocess.run(
    ["ls", "unknown_folder"],
    capture_output=True,
    text=True,
)

print(result.stdout)
print(result.stderr)
```

Si la commande échoue, le message d’erreur sera souvent dans `stderr`.

## Erreur typique

Lancer une commande sans capturer sa sortie.

```python
subprocess.run(["ls", "-la"])
```

La sortie apparaît dans le terminal, mais le programme Python ne peut pas facilement l’exploiter.

Autres erreurs fréquentes :

* ignorer `stderr` ;
* supposer que `stdout` contient toujours un résultat ;
* ne pas utiliser `text=True` et récupérer des bytes ;
* afficher la sortie sans vérifier si la commande a réussi.

## Règle à retenir

`stdout` contient le résultat normal.

`stderr` contient les erreurs ou messages de diagnostic.

```text
stdout → sortie attendue
stderr → erreur ou diagnostic
```

Utilise `capture_output=True` pour récupérer les deux.

Utilise `text=True` pour obtenir des chaînes de caractères plutôt que des bytes.

## Utilité en projet

Dans un projet d’automation, capturer `stdout` et `stderr` permet de savoir ce qu’une commande externe a réellement produit.

Exemples :

* récupérer le résultat d’une commande ;
* enregistrer un message d’erreur dans les logs ;
* afficher une erreur claire à l’utilisateur ;
* décider si le traitement peut continuer ou non.

Dans `data-contract-cli`, ce n’est pas central en V1, mais c’est utile pour comprendre comment intégrer proprement un outil système depuis Python.
