# ⚙️ Configuration du Workspace

Guide complet de configuration des workspaces.

## 📖 Syntaxe de Base
```python
with workspace("MyWorkspace"):
    configurations(["Debug", "Release"])
    platforms(["Windows", "Linux"])
    startproject("MainApp")
```

## 🔧 Options Disponibles

| Option | Description | Exemple |
|--------|-------------|---------|
| `configurations` | Profils de build | `["Debug", "Release"]` |
| `platforms` | Plateformes cibles | `["Windows", "Linux"]` |
| `startproject` | Projet par défaut | `"MainApp"` |
| `location` | Répertoire racine | `"."` |
| `usetoolchain` | charge une toolchain global | `"clang"` |

## 📚 Voir Aussi
- [Gestion des Projets](Project-Management)
- [Configurations](Filters-Configurations)
