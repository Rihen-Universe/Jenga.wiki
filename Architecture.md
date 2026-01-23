# 🏛️ Architecture du Système

Architecture interne de Jenga Build System.

## 📐 Vue d'Ensemble

```
Jenga/
├── core/
│   ├── api.py           # API Python
│   ├── loader.py        # Chargeur .jenga
│   ├── buildsystem.py   # Système de build
│   ├── variables.py     # Gestion variables
│   └── testbuilder.py   # Build des tests
├── Commands/
│   ├── build.py         # Commande build
│   ├── clean.py         # Commande clean
│   ├── run.py           # Commande run
│   └── package.py       # Commande package
├── utils/
│   ├── display.py       # Affichage
│   └── reporter.py      # Reporting
└── Unitest/             # Framework tests
```

## 🔄 Flux de Build

1. **Parsing** : Lecture du fichier .jenga
2. **Validation** : Vérification configuration
3. **Graph** : Calcul dépendances
4. **Compilation** : Build parallèle
5. **Linkage** : Création binaires
6. **Post-Build** : Commandes post-build

## 🧩 Modules Clés

### API Module
Fournit toutes les fonctions Python accessibles dans .jenga.

### Build System
Gère compilation, cache, parallélisme.

### Loader
Charge et exécute les fichiers .jenga.

### Test Builder
Génère et exécute les tests.

## 📚 Voir Aussi
- [Plugin System](Plugin-System)
- [Custom Skills](Custom-Skills)
