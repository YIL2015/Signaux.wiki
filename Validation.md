# Validation et robustesse (rôle C, avec tout le monde)

C'est ce qui fait la différence à la note : montrer **combien** ça marche, **quand** ça marche et **pourquoi** ça rate.

## Le principe
On compare `index_lu` (le programme) à `vrai_index` (noté à la main), **uniquement sur les photos de test** (1 photo sur 3, mises de côté au tout début par A).

## Ce qu'on mesure
1. **% d'index entièrement justes** : le nombre complet est correct.
2. **% de chiffres justes** : 168.9 lu comme 168.8 → 3 chiffres justes sur 4. Plus fin que la mesure 1.
3. **Erreur moyenne sur la consommation** en kWh : c'est ce qui compte vraiment pour l'utilisateur.

## Le tableau de robustesse (pour le poster)

| Condition | Nb de photos | Index justes | Taux |
|---|---|---|---|
| jour | | | |
| lampe | | | |
| faible lumière | | | |
| incliné | | | |
| flou | | | |
| reflet | | | |
| **Total** | | | |

Indice : une seule requête SQL avec `group by condition` et `count(*) filter (where index_lu = vrai_index)` remplit ce tableau.

## L'analyse des erreurs
Pour chaque erreur, noter :

- quel chiffre a été confondu avec lequel (1↔7, 3↔8, 5↔6, 8↔0…) ;
- pourquoi (reflet sur un segment, angle, seuillage trop fort, chiffres collés…).

Un **tableau de confusion** (chiffre réel en ligne, chiffre lu en colonne) est un très bon graphique pour le poster.

## Combien de tests ?
Au moins **50 photos de test**, avec au moins 5 photos par condition. Dire ces chiffres à l'état des lieux du 22/10 : c'est exactement ce qui est demandé.
