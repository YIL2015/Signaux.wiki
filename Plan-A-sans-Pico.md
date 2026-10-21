# Plan A — sans Pico (le plan qu'on suit)

**Budget : 2 semaines à temps plein = 10 jours de travail.** On a 4 projets en parallèle, donc on vise le minimum demandé, bien fait et bien validé. Rien de plus.

Les 10 jours sont à placer avant le 30 novembre, en gardant **au moins 2 jours de marge**. Par exemple : du lundi 9 au vendredi 20 novembre.

## Avant les 10 jours (dès cette semaine, quelques heures)

- [ ] Présenter l'état des lieux le jeudi 22/10 à 13h30.
- [ ] Créer le projet Supabase et la table (D) — voir [[Base de données|Base-de-donnees]].
- [ ] Commencer les photos (A). Le compteur avance lentement : il faut étaler les séances sur plusieurs jours de toute façon.
- [ ] Chacun installe le projet chez lui et lance le site vide.

## Semaine 1 — de la photo au nombre

| Jour | A — Données | B — Traitement | C — Reconnaissance | D — Site et base |
|---|---|---|---|---|
| J1 | Finir l'annotation (CSV), mettre 1 photo sur 3 de côté pour le test | Ouvrir les photos, trouver la zone des chiffres | Lire la doc ssocr, tester à la main sur 5 photos | Table Supabase prête, connexion depuis Python |
| J2 | Importer toutes les photos dans la base | Gris + flou + seuillage : chiffres blancs nets | Préparer la table des 7 segments | Calcul conso + moyenne, min, pic (avec le vrai index) |
| J3 | Aider B : photos difficiles (reflet, angle) | Découper chaque chiffre | Reconnaître un chiffre seul | Route `/api/data` qui renvoie du JSON |
| J4 | Aider C : vérifier les résultats à la main | Gérer les chiffres penchés / collés | Reconnaître un nombre complet (avec la virgule) | Page avec Chart.js qui affiche les vraies données |
| J5 | **Tous ensemble** : brancher la lecture → base → site. À la fin du jour, le graphique s'affiche avec l'index lu par le programme. | | | |

## Semaine 2 — vérifier et rendre

| Jour | A — Données | B — Traitement | C — Reconnaissance | D — Site et base |
|---|---|---|---|---|
| J6 | Préparer la démo (série de photos qui montre bien un pic) | Corriger les erreurs de prétraitement | Mesurer sur les photos de test, faire le tableau par condition | Garde-fou (index qui baisse) + affichage des rejets |
| J7 | Analyse des erreurs : **tous ensemble**, une seule amélioration ciblée | | | |
| J8 | Enregistrer la vidéo de démo de secours | Nettoyer et commenter son code | Graphiques de résultats pour le poster | Finitions du site, README |
| J9 | **Poster A1** : tout le monde écrit sa partie, D assemble | | | |
| J10 | Relecture, ZIP du code (sans mot de passe), dépôt Moodle | | | |

## Ce qu'on ne fait **pas** dans le plan A

- Le Pico et la caméra.
- La détection automatique de la zone des chiffres.
- Les compteurs à rouleaux.

Si tout est fini en avance → [[Plan B — avec Pico|Plan-B-avec-Pico]].

## Si on prend du retard

On coupe dans cet ordre :

1. L'amélioration du J7.
2. Les finitions du site.
3. Si la lecture automatique ne marche pas assez bien : on la présente **telle quelle** avec son taux de réussite et l'analyse des erreurs. Un résultat honnête et bien analysé vaut mieux qu'une démo truquée.
