# Timeout de commande

## Rôle du concept

Un timeout limite le temps maximum pendant lequel Python attend la fin d’une commande externe.

Il évite qu’un processus bloqué empêche tout le programme de continuer.

## Exemples

```python
import subprocess

result = subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True,
    timeout=5,
)
```

Avec gestion de l’erreur :

```python
try:
    result = subprocess.run(
        ["some-command"],
        capture_output=True,
        text=True,
        timeout=10,
    )
except subprocess.TimeoutExpired:
    raise CommandTimeoutError("Command timed out after 10 seconds")
```

## Erreur typique

Lancer une commande externe sans timeout.

```python
subprocess.run(["some-command"])
```

Si la commande reste bloquée, le programme Python peut attendre indéfiniment.

Autres erreurs fréquentes :

* mettre un timeout trop long ;
* ne pas gérer `TimeoutExpired` ;
* ne pas logger la commande concernée ;
* continuer comme si la commande avait réussi.

## Règle à retenir

Toute commande externe potentiellement lente ou incertaine doit avoir un timeout.

```text
commande externe → timeout obligatoire
```

Si le timeout est dépassé, l’échec doit être explicite.

## Utilité en projet

Dans un projet d’automation, le timeout protège le programme contre les commandes bloquées.

Exemples :

* outil système qui ne répond pas ;
* script externe trop long ;
* commande réseau bloquée ;
* processus qui attend une entrée utilisateur.

Dans `data-contract-cli`, ce n’est pas central en V1, mais le principe reste important : aucun traitement externe ne doit pouvoir bloquer l’exécution sans limite.
