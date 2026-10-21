# Organisation à 4

Chacun est **responsable** d'une partie, mais tout le monde aide les autres. Le responsable, c'est celui qui s'assure que sa partie est finie à temps.

## Les 4 rôles

| Rôle | Responsable de | Fichiers | Pages du wiki à lire |
|---|---|---|---|
| **A — Données** | Prendre les photos, noter le vrai index de chaque photo, les mettre dans la base | `static/images/`, fichier CSV d'annotation | *Prendre et annoter les photos*, *Base de données* |
| **B — Traitement d'image** | Préparer les photos : recadrer, gris, seuillage, découper les chiffres | `classes/` (classe de lecture) | *Traitement d'image* |
| **C — Reconnaissance + validation** | Transformer chaque chiffre découpé en nombre, mesurer le taux de réussite | `classes/` (classe de lecture), tableau de résultats | *Traitement d'image*, *Validation et robustesse* |
| **D — Site et base** | Supabase, calculs (moyenne, min, pic), routes Flask, page avec le graphique | `app.py`, `templates/`, `static/js/`, `static/css/` | *Le site Flask*, *Base de données* |

À la fin, **tout le monde** travaille sur le poster et la démo.

## Qui dépend de qui

- **A** doit fournir des photos annotées **très tôt** : sans elles, B et C ne peuvent rien tester.
- **B** donne à **C** des images de chiffres bien nettes (blanc sur noir).
- **C** donne à **D** un index lu pour chaque photo.
- **D** peut avancer **seul dès le début** : il travaille avec le vrai index noté à la main en attendant que la lecture automatique marche.

## Règles d'équipe

- [ ] Avant de travailler : **Pull** (récupérer le travail des autres).
- [ ] Une branche Git par tâche, fusion dans `main` quand ça marche.
- [ ] Chacun travaille surtout dans **ses** fichiers : moins de conflits.
- [ ] Ne **jamais** mettre de mot de passe ou de clé dans Git (fichier `.env` + `.gitignore`).
- [ ] Un point de 10 minutes chaque matin : ce que j'ai fini, ce que je fais, ce qui me bloque.
- [ ] Messages de commit clairs : « lecture : découpage des chiffres », « site : ajoute le minimum ».

## Livrables et responsable

- [ ] Slides de l'état des lieux (22/10) — tout le monde, une slide chacun
- [ ] Photos annotées (≥ 150) — A
- [ ] Lecture de l'index — B + C
- [ ] Site avec moyenne, minimum, pic — D
- [ ] Tableau de validation — C
- [ ] Poster A1 — tout le monde, D assemble
- [ ] Code ZIP + README — D
- [ ] Vidéo de démo de secours — A
