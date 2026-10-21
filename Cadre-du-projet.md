# Base de données (Supabase)

**Une seule table**, appelée `releves`. Tout le reste (consommation, moyenne, minimum, pic, taux de réussite) se **calcule** en Python : on ne le stocke pas.

## Les colonnes

| Colonne | Type Postgres à utiliser | Qui la remplit | À quoi elle sert |
|---|---|---|---|
| `id` | entier auto-incrémenté, clé primaire | la base | identifiant |
| `image` | texte, unique, obligatoire | A (import) | nom du fichier dans `static/images/` |
| `date_releve` | date + heure avec fuseau (`timestamptz`) | A (import) | moment de la photo |
| `vrai_index` | nombre décimal (`numeric`) | A, **à la main** | la bonne réponse, pour vérifier le programme |
| `index_lu` | nombre décimal (`numeric`), peut être vide | le programme | ce que notre lecture a trouvé |
| `condition` | texte | A | `jour`, `lampe`, `faible`, `incline`, `flou` ou `reflet` |

### Pourquoi pas moins de colonnes ?
- Sans `vrai_index`, impossible de prouver que le programme lit juste. Or la validation est demandée.
- Sans `condition`, impossible de faire le tableau « ça marche dans quelles conditions ».

### Pourquoi les photos ne sont pas dans la base ?
Une image dans une table, c'est lourd et lent. La photo reste dans `static/images/` (Flask l'affiche directement) et la table garde seulement son **nom**.

## Créer la table

Deux façons, au choix :

- **À la souris** : Supabase › *Table Editor* › *New table*, puis ajouter les colonnes du tableau ci-dessus.
- **En SQL** : Supabase › *SQL Editor*. Mots-clés à chercher : `create table`, `generated always as identity primary key`, `unique`, `not null`, `numeric(10,2)`, `timestamptz`.

Ensuite, garder le SQL de création dans un fichier du projet (par exemple `database/schema.sql`) : c'est utile pour le README et le jury.

## Se connecter depuis Python

- Dans Supabase, bouton **Connect** : copier l'adresse **Session pooler** (elle marche sur tous les réseaux).
- La mettre dans `.env`, la lire avec `python-dotenv` (`load_dotenv()`, puis `os.environ`).
- Deux choix de bibliothèque :
  - **psycopg** (on écrit du SQL soi-même) : `psycopg.connect()`, `execute()`, `fetchall()`. Regarder `row_factory=dict_row` pour avoir des dictionnaires.
  - **supabase-py** (pas de SQL) : `create_client()`, `.table("releves").select()`, `.insert()`, `.update()`, `.upsert()`.

## Requêtes dont on aura besoin

| Besoin | Mots-clés SQL |
|---|---|
| Tous les relevés dans l'ordre | `select … order by date_releve` |
| Ceux pas encore lus | `where index_lu is null` |
| Ajouter sans doublon | `insert … on conflict (image) do update` |
| Sauver l'index lu | `update … set index_lu = … where image = …` |
| Taux de réussite par condition | `group by condition`, `count(*) filter (where …)` |

## Sécurité
- Le mot de passe de la base ne va **jamais** sur GitHub ni dans le ZIP Moodle. Rendre un `.env.example` vide à la place.
- Supabase conseille d'activer **RLS** (Row Level Security) sur la table. Comme notre code se connecte avec le mot de passe de la base, il n'est pas bloqué.
