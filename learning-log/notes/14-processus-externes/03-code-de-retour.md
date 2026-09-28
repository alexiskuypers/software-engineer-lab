# Code de retour

## Rôle du concept

Le code de retour indique si une commande externe s’est terminée avec succès ou avec une erreur.

Avec `subprocess`, ce code est accessible via `result.returncode`.

Par convention :

* `0` signifie succès ;
* une autre valeur indique un échec ou une situation particulière.

## Exemples

```python id="s0zb6u"
import subprocess

result = subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True,
)

if result.returncode == 0:
    print("Command succeeded")
else:
    print("Command failed")
```

Avec une commande qui échoue :

```python id="djhkx0"
result = subprocess.run(
    ["ls", "unknown_folder"],
    capture_output=True,
    text=True,
)

print(result.returncode)
print(result.stderr)
```

## Erreur typique

Ignorer le code de retour.

```python id="idn048"
result = subprocess.run(["some-command"])
```

Le programme continue même si la commande externe a échoué.

Autres erreurs fréquentes :

* supposer que la commande a réussi ;
* lire `stdout` sans vérifier `returncode` ;
* ignorer `stderr` en cas d’échec ;
* ne pas transformer l’échec en erreur explicite.

## Règle à retenir

Après une commande externe, il faut vérifier si elle a réussi.

```text id="htqtlo"
returncode == 0 → succès
returncode != 0 → échec à traiter
```

On peut aussi utiliser `check=True` pour demander à Python de lever une exception si la commande échoue.

```python id="tgocyr"
subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True,
    check=True,
)
```

## Utilité en projet

Dans un projet d’automation, le code de retour permet de décider si le traitement peut continuer.

Exemples :

* commande réussie → continuer ;
* commande échouée → logger l’erreur ;
* commande échouée → arrêter proprement ;
* commande échouée → retourner un exit code adapté.

Dans `data-contract-cli`, ce principe rejoint les exit codes du projet :

```text id="wtsmbu"
0 → validation réussie
1 → erreurs de données
2 → contrat invalide
3 → erreur fichier
4 → erreur inattendue
```

Le but est toujours le même : ne pas masquer un échec.
