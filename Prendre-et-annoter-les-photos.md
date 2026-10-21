# Prendre et annoter les photos (rôle A)

## Trouver un compteur
- Un compteur électrique avec un **écran à chiffres 7 segments** (chiffres en petits bâtons).
- À éviter : les compteurs à rouleaux mécaniques et les compteurs intelligents dont l'écran s'éteint ou défile.
- Si personne n'en a : une **prise wattmètre** (prise avec un petit écran) marche aussi, et on peut faire varier la consommation en branchant une bouilloire ou un radiateur. C'est pratique pour avoir un vrai **pic** dans la démo.

## Prendre les photos
- Téléphone **posé ou sur un trépied**, toujours **au même endroit**, de face, à 20–40 cm.
- Une photo toutes les 5 minutes : une appli de **time-lapse** ou d'**intervalle** le fait toute seule.
- Le compteur avance lentement : étaler les séances sur plusieurs heures ou jours.
- Varier **exprès** les conditions, pour tester la robustesse : jour, lampe, faible lumière, léger angle, léger flou, reflet.

**Objectif : au moins 150 photos.**

## Nommer les fichiers
Mettre la date et l'heure dans le nom : `2026-10-22_15-30.jpg`. Pas de doublon possible et l'ordre est évident. Les ranger dans `static/images/`.

## Annoter : le fichier CSV
Une ligne par photo. Le **vrai index** est lu **à l'œil** sur la photo.

| image | date_releve | vrai_index | condition |
|---|---|---|---|
| 2026-10-22_15-30.jpg | 2026-10-22 15:30:00+02 | 168.80 | jour |
| 2026-10-22_15-35.jpg | 2026-10-22 15:35:00+02 | 168.90 | lampe |

- `+02` = heure d'été belge, `+01` = heure d'hiver (à partir du 25 octobre).
- `condition` : un seul mot parmi `jour`, `lampe`, `faible`, `incline`, `flou`, `reflet`.
- Le point comme séparateur décimal (168.80, pas 168,80).

## Mettre de côté les photos de test
**Avant** que B et C commencent à régler leur programme : choisir 1 photo sur 3 comme **photo de test**. On ne s'en sert pas pendant le réglage, seulement à la fin pour mesurer le résultat. Sinon, on triche sans le vouloir.

## Importer dans la base
Écrire un petit script qui lit le CSV et ajoute chaque ligne dans la table.

- Lire le CSV : module `csv`, classe `DictReader`.
- Transformer le texte en date : `datetime.fromisoformat()`.
- Vérifier que la photo existe : `pathlib.Path(...).exists()`.
- Ajouter dans la base : la méthode `ajouter_releve()` de la classe `BaseDeDonnees`.
