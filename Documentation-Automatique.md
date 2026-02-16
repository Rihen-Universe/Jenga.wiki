## Documentation-Automatique

# Génération automatique de documentation

Jenga peut extraire la documentation directement depuis les commentaires de votre code source et générer une documentation au format Markdown (HTML/PDF à venir).

## Commande `jenga docs`

```bash
jenga docs extract [options]
```

Options principales :
- `--project <nom>` : ne documenter qu'un projet spécifique
- `--output <dossier>` : dossier de sortie (défaut : `docs/`)
- `--format markdown|html|pdf|all` : format de sortie (actuellement seul markdown est pleinement implémenté)
- `--include-private` : inclure les membres privés
- `--verbose` : afficher les fichiers traités

Autres sous-commandes :
- `jenga docs stats` : statistiques sur la documentation
- `jenga docs list` : lister les éléments documentés
- `jenga docs clean` : nettoyer les fichiers générés

## Syntaxe des commentaires

La documentation est extraite des commentaires **Doxygen‑style** :

- Blocs : `/** ... */`
- Lignes : `/// ...`

Tags supportés :
- `@brief` : description courte
- `@param` : paramètre de fonction
- `@tparam` : paramètre template
- `@return`, `@retval` : valeur de retour
- `@throws` : exception levée
- `@example`, `@code ... @endcode` : exemple de code
- `@note`, `@warning`, `@see` : notes diverses
- `@since`, `@deprecated` : versions
- `@author`, `@date` : métadonnées

Exemple :

```cpp
/**
 * @brief Calcule la somme de deux entiers.
 * @param a premier entier
 * @param b second entier
 * @return a + b
 */
int add(int a, int b);
```

## Structure générée

Après extraction, vous obtenez une arborescence :

```
docs/
  MonProjet/
    markdown/
      index.md
      api.md
      search.md
      stats.md
      files/
      namespaces/
      types/
```

Le fichier `index.md` est la page d'accueil de la documentation.

## Utilisation typique

```bash
jenga docs extract --format markdown --output docs/monprojet
jenga docs stats --project MonProjet --json
```
