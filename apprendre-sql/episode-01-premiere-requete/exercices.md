# Épisode 1 · Cinq exercices

## Avant de commencer

Dans l'onglet de la vidéo, https://shell.duckdb.org, la table `prenoms` est déjà chargée. Onglet fermé entre-temps ? Colle cette ligne, puis Entrée :

```sql
CREATE TABLE prenoms AS SELECT * FROM read_csv('https://raw.githubusercontent.com/k4nsuke/pandadata/main/donnees/prenoms-1900-2025.csv.gz');
```

Si ton résultat est le même que celui donné, c'est bon.

## 1 · Deux colonnes, cinq lignes

Affiche les colonnes `prenom` et `valeur`. Garde seulement cinq lignes.

Résultat à trouver :

| prenom | valeur |
|---|---|
| GABRIEL | 4625 |
| NOAH | 3465 |
| LÉO | 3420 |
| RAPHAËL | 3285 |
| LOUIS | 3260 |

## 2 · Toutes les colonnes, dix lignes

Affiche toutes les colonnes de la table, mais seulement dix lignes.

Résultat à trouver : cinq colonnes (`sexe`, `prenom`, `periode`, `valeur`, `rang`) et dix lignes. La première est `1, GABRIEL, 2025, 4625, 1`, la dixième `1, MAËL, 2025, 2700, 10`.

## 3 · Les lignes les plus anciennes

Affiche `prenom` et `periode`, triés par année, la plus ancienne en premier. Garde cinq lignes.

Résultat à trouver : cinq lignes, avec 1900 dans la colonne `periode` des cinq.

## 4 · 1900, du plus donné au moins donné

Affiche `prenom`, `periode` et `valeur`. Trie d'abord par année, la plus ancienne en premier, puis par nombre, le plus grand en premier. Garde cinq lignes.

Résultat à trouver :

| prenom | periode | valeur |
|---|---|---|
| MARIE | 1900 | 48695 |
| JEAN | 1900 | 14090 |
| JEANNE | 1900 | 13980 |
| LOUIS | 1900 | 9040 |
| MARGUERITE | 1900 | 8055 |

## 5 · Les dix plus grosses lignes du fichier

Affiche `prenom`, `periode` et `valeur`, triés du plus grand nombre au plus petit. Garde dix lignes, et compte les Marie.

Résultat à trouver :

| prenom | periode | valeur |
|---|---|---|
| JEAN | 1946 | 53380 |
| MARIE | 1901 | 52125 |
| MARIE | 1902 | 51835 |
| JEAN | 1947 | 51185 |
| MARIE | 1903 | 50395 |
| MARIE | 1904 | 50110 |
| MARIE | 1905 | 48950 |
| MARIE | 1900 | 48695 |
| MARIE | 1906 | 48430 |
| MARIE | 1908 | 47435 |

---

*Tout ce qui suit est en plus : à lire si tu bloques, ou une fois fini.*

## Si ça ne marche pas

- `Table with name prenoms does not exist` : l'onglet a été fermé ou rechargé. Recolle la ligne de chargement.
- Après Entrée, le shell attend la suite au lieu de répondre : il manque le point-virgule à la fin.
- `syntax error` : relis l'ordre des mots. Toujours `SELECT`, puis `FROM`, puis `ORDER BY`, puis `LIMIT`.
- `Referenced column … not found` : un nom de colonne est mal écrit. Les noms n'ont pas d'accent : `prenom`, `periode`.

## Si ton résultat est un peu différent

- Exercices 1 et 2 : sans tri, la base ne promet aucun ordre. Ce sont le plus souvent les premières lignes du fichier, celles données plus haut. Si tu en vois d'autres, ta requête est bonne quand même.
- Exercice 3 : 1 733 lignes sont à égalité sur 1900, et la base en prend cinq. Les prénoms peuvent changer d'une fois à l'autre ; seule l'année compte.

## Les solutions

Essaie d'abord. Vraiment.

```sql
-- 1 · Deux colonnes, cinq lignes
SELECT prenom, valeur
FROM prenoms
LIMIT 5;

-- 2 · Toutes les colonnes, dix lignes
SELECT *
FROM prenoms
LIMIT 10;

-- 3 · Les lignes les plus anciennes
SELECT prenom, periode
FROM prenoms
ORDER BY periode
LIMIT 5;

-- 4 · 1900, du plus donné au moins donné
SELECT prenom, periode, valeur
FROM prenoms
ORDER BY periode, valeur DESC
LIMIT 5;

-- 5 · Les dix plus grosses lignes du fichier
SELECT prenom, periode, valeur
FROM prenoms
ORDER BY valeur DESC
LIMIT 10;
```

## Ce qu'il fallait voir

- Exercice 3 : sans `DESC`, `ORDER BY` part du plus petit. Ici, la première année du fichier.
- Exercice 4 : chaque colonne du tri a son propre sens. En 1900, Marie : 48 695, plus de trois fois Jean, le deuxième.
- Exercice 5 : huit lignes sur dix sont des Marie, et pourtant la première est Jean. Une ligne, c'est une seule année. Pour savoir quel prénom gagne en tout, il faut additionner : c'est l'épisode 3.

## La table

Cinq colonnes : `sexe` (1 garçon, 2 fille), `prenom`, `periode` (l'année), `valeur` (le nombre d'enfants) et `rang` (la place du prénom cette année-là). 724 645 lignes, de 1900 à 2025.

Fichier : INSEE, Fichier des prénoms, édition 2026, Licence Ouverte.
