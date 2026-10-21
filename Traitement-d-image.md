# Traitement d'image (rôles B et C)

But : transformer une photo du compteur en un nombre (l'index). Tout se passe dans la classe `LecteurCompteur`. On utilise **OpenCV** (`pip install opencv-python`, puis `import cv2`).

## Étape 1 — Recadrer sur les chiffres (B)
Les photos sont prises toujours au même endroit, donc l'écran est toujours au même endroit sur l'image. On règle la zone **une seule fois**.

- Ouvrir une photo dans Paint ou GIMP, noter les coordonnées du coin haut-gauche et bas-droite de l'écran.
- En Python, une image OpenCV est un tableau : recadrer = `image[y1:y2, x1:x2]` (attention : **y d'abord**).
- Fonction pour charger : `cv2.imread()`. Pour voir le résultat : `cv2.imshow()` + `cv2.waitKey()`, ou `cv2.imwrite()` pour sauver.

## Étape 2 — Noir et blanc (B)
| Ce qu'on fait | Fonction OpenCV | Pourquoi |
|---|---|---|
| Passer en gris | `cv2.cvtColor()` avec `cv2.COLOR_BGR2GRAY` | La couleur ne sert à rien ici |
| Adoucir le bruit | `cv2.GaussianBlur()` | Enlève les petits points parasites |
| Seuillage | `cv2.threshold()` avec `cv2.THRESH_OTSU` | OpenCV choisit seul le bon seuil |
| Inverser si besoin | option `cv2.THRESH_BINARY_INV` | On veut des chiffres **blancs** sur fond **noir** |

Si la lumière varie beaucoup sur une même photo : essayer `cv2.adaptiveThreshold()`.
Si des segments sont coupés : essayer `cv2.dilate()` ou `cv2.morphologyEx()` pour les recoller.

**C'est réussi quand :** sur toutes les photos de réglage, on voit des chiffres blancs nets et un fond noir propre.

## Étape 3 — Découper chaque chiffre (B)
Deux méthodes, essayer la plus simple d'abord :

1. **Contours** : `cv2.findContours()` puis `cv2.boundingRect()` pour avoir un rectangle par chiffre. Trier les rectangles de gauche à droite (par leur `x`). Ignorer les rectangles trop petits (le point décimal, les poussières).
2. **Colonnes** : si tous les chiffres ont la même largeur, couper l'image en N parts égales.

Piège : sur beaucoup de compteurs, les chiffres sont **penchés** (en italique) et se touchent. Piste : redresser l'image avec `cv2.getAffineTransform()` + `cv2.warpAffine()` (un « cisaillement ») avant de découper.

Le **point décimal** : soit on le détecte (petit contour en bas), soit on sait d'avance combien il y a de décimales sur ce compteur (le plus simple).

## Étape 4 — Reconnaître un chiffre (C)
Commencer par la méthode la plus simple, passer à la suivante seulement si ça ne suffit pas.

### Méthode 1 : ssocr (outil tout prêt)
`ssocr` = *Seven Segment Optical Character Recognition*. Un programme fait exprès pour les afficheurs 7 segments. On l'appelle depuis Python avec `subprocess.run()`. Tesseract, lui, est **mauvais** sur ce type de chiffres.

### Méthode 2 : les 7 segments (à coder soi-même, recommandé)
Chaque chiffre est fait de 7 segments, nommés a à g :

```
 aaa
f   b
 ggg
e   c
 ddd
```

Pour chaque chiffre découpé :

1. Définir 7 petites zones, une par segment.
2. Pour chaque zone, compter les pixels blancs (`cv2.countNonZero()`). Si plus de ~50 % sont blancs, le segment est **allumé**.
3. Comparer la combinaison obtenue à une table (un dictionnaire Python) :

| Chiffre | Segments allumés |
|---|---|
| 0 | a b c d e f |
| 1 | b c |
| 2 | a b d e g |
| 3 | a b c d g |
| 4 | b c f g |
| 5 | a c d f g |
| 6 | a c d e f g |
| 7 | a b c |
| 8 | a b c d e f g |
| 9 | a b c d f g |

Attention : le « 1 » est très étroit. Un rectangle beaucoup plus fin que les autres = c'est sûrement un 1.

### Méthode 3 : comparaison avec des modèles
Garder une image propre de chaque chiffre 0–9, puis comparer avec `cv2.matchTemplate()`. Plus sensible à la taille et à l'angle.

## Étape 5 — Assembler le nombre (C)
Coller les chiffres dans l'ordre, ajouter la virgule à la bonne place, convertir en `float`. Si un seul chiffre n'est pas reconnu → renvoyer « rien » (`None`) plutôt qu'un faux nombre.

## Pour déboguer
- Sauver les images intermédiaires (`cv2.imwrite()`) : gris, seuillé, chaque chiffre découpé. 90 % des bugs se voient à l'œil.
- Ces images intermédiaires sont **parfaites pour le poster** : elles montrent la méthode.
