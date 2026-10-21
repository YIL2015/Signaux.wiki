# Le site Flask (rôle D)

Le site est déjà commencé dans `app.py` (classe `Application`) et `templates/index.html` (graphique Chart.js en mode test).

## Comment ça marche

1. Le navigateur demande `/` → Flask renvoie la page HTML (`render_template()`).
2. Le JavaScript de la page appelle `/api/data` avec `fetch()`.
3. Flask lit la base, calcule, et renvoie du **JSON**.
4. Le JavaScript remplit les chiffres et dessine le graphique avec Chart.js.

Avantage : le Pico (plan B) pourra parler au même site sans rien changer.

## Ce que `/api/data` doit renvoyer

La page de votre collègue attend déjà ce format (voir `DONNEES_TEST` dans `index.html`) :

| Clé | Contenu |
|---|---|
| `points` | liste d'intervalles, chacun avec `t` (date en texte ISO) et `conso` (kWh) |
| `stats.moyenne` | moyenne des consommations |
| `stats.max` et `stats.max_t` | le pic et sa date |
| `stats.total` | consommation totale |

À **ajouter** : `stats.min` (le minimum est demandé), et si possible le taux de réussite et la liste des lectures rejetées.

Indices Flask :

- Une méthode de route qui renvoie un `dict` → Flask le transforme en JSON tout seul (sinon `jsonify()`).
- Lire un paramètre d'URL (`/api/data?source=vrai`) : `request.args.get()`.
- Les routes sont déjà déclarées avec `add_url_rule()` dans `_enregistrer_routes()`.

## Les calculs (classe `AnalyseConsommation`)
- Trier les relevés par date (`sorted()` avec `key=`).
- Pour chaque relevé à partir du 2ᵉ : `conso = index − index précédent`.
- **Garde-fou** : si `conso < 0`, la lecture est fausse → on la met dans les rejets et on ne l'utilise pas.
- Moyenne : `sum()` / `len()`. Minimum et pic : `min()`, `max()` (avec `key=` pour garder la date du pic).
- Arrondir avec `round(x, 2)` pour l'affichage.

## Astuce : avancer sans attendre la lecture automatique
Prévoir un paramètre `source` :

- `source=vrai` → les calculs utilisent `vrai_index` (noté à la main).
- `source=lu` → ils utilisent `index_lu` (le programme).

Comme ça, le site est **fini et testable dès la semaine 1**, même si B et C n'ont pas fini. Et pour la démo, on peut montrer les deux courbes et comparer.

## La page (Chart.js)
- Passer `MODE_TEST` à `false` quand `/api/data` marche.
- Ajouter une carte pour le **minimum**.
- Mettre le **pic** en évidence : un 3ᵉ jeu de données (*dataset*) avec un seul point, ou l'option `pointRadius` / `pointBackgroundColor` qui change pour ce point.
- Déplacer le script dans `static/js/script.js` et le lier avec `url_for('static', filename='js/script.js')`.
- Doc Chart.js à lire : *Line Chart*, *Datasets*, *Point Styling*, *Axes › Title*.

## Lancer
- `python app.py` puis ouvrir `http://127.0.0.1:5000`.
- `debug=True` recharge le site à chaque modification du code.
