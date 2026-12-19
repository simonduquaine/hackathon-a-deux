# Hackathon à deux

Notre projet créé de zéro, ensemble, en deux jours, en discutant avec Claude.

## Les branches

| Branche | Rôle |
|---|---|
| `main` | Ce qui est en ligne. On n'y pousse jamais directement. |
| `qa` | On teste ici avant de mettre en ligne. |
| `dev` | Toutes les features terminées se retrouvent ici. |
| `feature/...` | Une branche par feature, créée depuis `dev`. |

Le chemin d'une feature : `feature/...` → `dev` → `qa` → `main`.

## Nommer les branches

- `feature/nom-court` : une nouveauté
- `fix/nom-court` : un bug
- `chore/nom-court` : config, mise en ligne, dépendances

Minuscules, tirets, sans accents. Exemple : `feature/score-joueur`.

## Pour chaque feature

```bash
git checkout dev
git pull
git checkout -b feature/nom-court
# ... on code avec Claude ...
git add .
git commit -m "feat: ce qu'on a fait"
git push -u origin feature/nom-court
```

Puis une pull request vers `dev`. Ou plus simple, on demande à Claude :
« Pousse notre branche et ouvre une pull request vers dev. »
