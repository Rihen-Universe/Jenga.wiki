# 🔤 Variables Intégrées

Variables disponibles dans les fichiers .jenga.

## 🏢 Workspace Variables

| Variable | Description | Exemple |
|----------|-------------|---------|
| `%{wks.name}` | Nom workspace | `"MyApp"` |
| `%{wks.location}` | Répertoire workspace | `"/path/to/workspace"` |

## 📦 Project Variables

| Variable | Description | Exemple |
|----------|-------------|---------|
| `%{prj.name}` | Nom projet | `"Game"` |
| `%{prj.location}` | Répertoire projet | `"Game/"` |

## ⚙️ Configuration Variables

| Variable | Description | Exemple |
|----------|-------------|---------|
| `%{cfg.buildcfg}` | Configuration | `"Debug"`, `"Release"` |
| `%{cfg.platform}` | Plateforme | `"Windows"`, `"Linux"` |
| `%{cfg.architecture}` | Architecture | `"x64"`, `"ARM"` |

## 📁 Path Variables

| Variable | Description |
|----------|-------------|
| `%{cfg.objdir}` | Répertoire objets |
| `%{cfg.targetdir}` | Répertoire sortie |

## 💡 Utilisation
```python
targetdir("Build/%{cfg.buildcfg}/%{prj.name}")
# Résultat: Build/Debug/Game
```

## 📚 Voir Aussi
- [API Reference](API-Reference)
