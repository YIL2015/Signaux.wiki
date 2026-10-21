# À quoi sert chaque fichier

> ⚠️ Avant de commencer : faire un **Pull**. Le commit « flask » sur GitHub contient `app.py` et une première version de `index.html`, qui ne sont peut-être pas encore sur votre PC.

## Ce qui existe déjà

| Fichier / dossier | À quoi il sert | État |
|---|---|---|
| `app.py` | Le site Flask, écrit sous forme d'une classe `Application`. Contient les routes `/` (la page), `/api/data` (les données en JSON) et `/upload` (pour le Pico, plus tard). | Squelette : les méthodes renvoient des données vides |
| `main.py` | Ancien point d'entrée. | ⚠️ Plante : `response` n'existe pas dans Flask (c'est `Response` ou `make_response`), et `sqlite3` n'est plus utile avec Supabase. **Décider** : soit on le supprime, soit il sert seulement à lancer `Application`. Un seul point d'entrée. |
| `templates/index.html` | La page web. Utilise Chart.js. Contient une variable `MODE_TEST` : `true` = données bidon, `false` = vraies données venant de `/api/data`. | Fonctionne en mode test |
| `static/css/style.css` | Le style de la page. | Vide |
| `static/js/script.js` | Le JavaScript de la page (on peut y déplacer le script de `index.html`). | Vide |
| `classes/` | Nos classes Python (POO). `__init__.py` permet d'écrire `from classes import ...`. | Vide |
| `MicroPython/main.py` | Le code du Pico (plan B). | Vide, normal |
| `wiki/` | Ces pages, à publier dans l'onglet Wiki de GitHub. | — |
| `ressources/` | Les PDF : consignes, plan, guide technique. | — |
| `.idea/` | Réglages de PyCharm. Ne pas y toucher. | — |

## Ce qu'il reste à créer

| Fichier | À quoi il sert | Qui |
|---|---|---|
| `.env` | Le mot de passe / l'adresse de connexion Supabase. **Jamais dans Git.** | D |
| `.gitignore` | Dit à Git d'ignorer `.env`, `__pycache__/`, `venv/`. | D |
| `requirements.txt` | La liste des bibliothèques à installer (`flask`, `opencv-python`, `python-dotenv`, un client Postgres ou Supabase). | D |
| `static/images/` | Les photos du compteur. | A |
| Un fichier CSV | Une ligne par photo : nom du fichier, date, vrai index, condition. | A |
| Les classes ci-dessous | Le cœur du programme. | B, C, D |

## Les classes proposées

Ce sont des **suggestions de noms et de rôles**. À vous d'écrire le contenu. Une classe = une responsabilité = un fichier dans `classes/`.

### `Releve` — une photo et ce qu'on sait dessus (D)
Représente une ligne de la table.

- **Attributs** : `image`, `date_releve`, `vrai_index`, `index_lu`, `condition`.
- **Indice** : regarder `@dataclass` (module `dataclasses`) : ça évite d'écrire `__init__` à la main.
- **Méthode utile** : `est_juste()` → vrai si `index_lu` égale `vrai_index`, rien si l'un des deux manque.

### `BaseDeDonnees` — la seule classe qui parle à Supabase (D)
- `__init__()` : lit l'adresse de connexion dans `.env`.
- `tous_les_releves()` → liste de `Releve` triés par date.
- `releves_sans_lecture()` → ceux dont `index_lu` est vide.
- `ajouter_releve(releve)` → ajoute une photo (ou la met à jour si elle existe déjà).
- `enregistrer_index_lu(releve)` → sauvegarde ce que le programme a lu.

### `LecteurCompteur` — photo → nombre (B et C)
- `__init__(dossier_images, zone)` : `zone` = les coordonnées de l'écran du compteur sur la photo.
- `pretraiter(nom_image)` → image noir et blanc, chiffres en blanc (B).
- `decouper_chiffres(image)` → liste de petites images, une par chiffre (B).
- `reconnaitre_chiffre(image_chiffre)` → un chiffre de 0 à 9 (C).
- `lire(nom_image)` → l'index complet, ou rien si la lecture échoue (C).

### `AnalyseConsommation` — les calculs (D)
- `__init__(releves, source)` : `source` dit si on utilise l'index lu ou le vrai index.
- `consommations()` → pour chaque intervalle : la date et `index − index précédent`. Rejette les index qui baissent.
- `statistiques()` → moyenne, minimum, maximum (pic) et sa date, total.
- `taux_de_reussite()` → % de photos où `index_lu` = `vrai_index`.

### `Application` — le site (D, déjà commencée dans `app.py`)
- `getPage()` → renvoie la page.
- `getData()` → utilise `BaseDeDonnees` puis `AnalyseConsommation`, renvoie le JSON pour le graphique.
- `upload()` → plan B.

## Comment les morceaux s'enchaînent

```
photos + CSV ──> BaseDeDonnees.ajouter_releve()        (A)
                        │
LecteurCompteur.lire() ─┴─> BaseDeDonnees.enregistrer_index_lu()   (B, C)
                        │
Application.getData() ──┴─> AnalyseConsommation ──> JSON ──> Chart.js   (D)
```

Pas besoin d'aller plus loin en POO : pas d'héritage, pas d'interfaces. Pour un projet de 2 semaines, 4 ou 5 classes simples suffisent.
