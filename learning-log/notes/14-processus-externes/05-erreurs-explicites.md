# Erreurs explicites

## Rôle du concept

Une erreur explicite transforme l’échec d’une commande externe en message clair et exploitable.

Le programme ne doit pas laisser une commande échouer silencieusement.

Il doit indiquer :

* quelle commande a échoué ;
* avec quel code de retour ;
* ce que la commande a écrit dans `stderr` ;
* si le traitement peut continuer ou non.

## Exemples

```python
import subprocess

result = subprocess.run(
    ["ls", "unknown_folder"],
    capture_output=True,
    text=True,
    timeout=5,
)

if result.returncode != 0:
    raise CommandExecutionError(
        f"Command failed with code {result.returncode}: {result.stderr.strip()}"
    )
```

Avec `check=True` :

```python
try:
    subprocess.run(
        ["ls", "unknown_folder"],
        capture_output=True,
        text=True,
        timeout=5,
        check=True,
    )
except subprocess.CalledProcessError as error:
    raise CommandExecutionError(
        f"Command failed: {error.stderr}"
    ) from error
```

## Erreur typique

Ignorer l’échec d’une commande externe.

```python
subprocess.run(["some-command"])
```

Le programme continue même si la commande a échoué.

Autres erreurs fréquentes :

* ne pas lire `stderr` ;
* afficher seulement `"command failed"` ;
* masquer le code de retour ;
* ne pas relier l’erreur à l’étape concernée ;
* capturer l’erreur puis continuer comme si tout était normal.

## Règle à retenir

Une commande externe doit produire un résultat clair :

```text
succès → continuer
échec → erreur explicite
timeout → erreur explicite
```

Un bon message d’erreur doit contenir la commande, le code de retour et la cause connue.

## Utilité en projet

Dans un projet d’automation, les erreurs explicites évitent de masquer les échecs d’outils externes.

Exemples :

* commande introuvable ;
* permission refusée ;
* fichier d’entrée absent ;
* processus terminé avec erreur ;
* commande bloquée par timeout.

Dans `data-contract-cli`, ce point n’est pas central en V1, mais il prépare les futurs projets d’automation où Python devra lancer des outils système ou scripts externes.

Objectif : un échec externe doit être visible, compréhensible et corrigeable.
