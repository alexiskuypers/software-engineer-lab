# Mapping de réponse

## Rôle du concept

Le mapping de réponse consiste à transformer la réponse brute d’une API externe en structure métier propre.

Une API externe retourne souvent un JSON avec ses propres noms de champs, formats et conventions.

Le rôle du mapping est de convertir cette réponse en donnée utilisable par ton programme.

## Exemples

Réponse API brute :

```json id="und2hn"
{
  "id": "C-123",
  "email_address": "CLIENT@EXAMPLE.COM",
  "active": true
}
```

Mapping vers une structure métier :

```python id="rdv4ci"
def map_customer_response(payload: dict) -> dict:
    return {
        "customer_id": payload["id"],
        "email": payload["email_address"].lower(),
        "is_active": payload["active"],
    }
```

Utilisation :

```python id="t0y7l4"
response = requests.get(url, timeout=5)
response.raise_for_status()

customer = map_customer_response(response.json())
```

## Erreur typique

Utiliser directement la réponse brute partout dans le code.

```python id="p215cv"
email = response.json()["email_address"]
```

Cela couple ton programme au format exact de l’API externe.

Si l’API change un champ, l’erreur peut se propager partout.

## Règle à retenir

Une réponse API doit être transformée à la frontière du programme.

```text id="tw320m"
réponse API brute → mapping → structure métier propre
```

La logique métier ne doit pas dépendre directement du JSON externe.

Le mapping doit vérifier les champs importants et produire une erreur claire si la réponse est invalide ou incomplète.

## Utilité en projet

Dans une future version de `data-contract-cli`, le mapping de réponse serait utile pour enrichir ou vérifier des lignes CSV via une API externe.

Exemple :

```text id="ssgqxi"
customer_id dans le CSV → appel API → réponse brute → donnée métier normalisée
```

Cela permettrait de convertir une réponse externe en structure claire avant de l’utiliser dans la validation.

Exemple :

```python id="sqax6c"
{
    "customer_id": "C-123",
    "email": "client@example.com",
    "is_active": True,
}
```

Le mapping évite de mélanger format externe, réseau et logique métier.
