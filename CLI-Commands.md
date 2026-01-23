# 💻 Commandes CLI

Référence complète des commandes en ligne de commande.

## 🔨 Build Commands

### jenga build
```bash
jenga build                      # Build tout
jenga build --config Release     # Configuration spécifique
jenga build --project App        # Projet spécifique
jenga build -j 8                 # 8 jobs parallèles
jenga build --verbose            # Mode verbeux
```

### jenga rebuild
```bash
jenga rebuild                    # Rebuild complet
```

### jenga clean
```bash
jenga clean                      # Nettoyer
jenga clean --all                # Nettoyer tout
```

## ▶️ Run Commands

### jenga run
```bash
jenga run                        # Exécuter projet par défaut
jenga run --project App          # Projet spécifique
jenga run -- arg1 arg2           # Avec arguments
```

## 📦 Package Commands

### jenga package
```bash
jenga package --platform Android --format APK
jenga package --platform iOS --format IPA
```

## ℹ️ Info Commands

### jenga info
```bash
jenga info                       # Info workspace
jenga info --project App         # Info projet
```

### jenga diagnose
```bash
jenga diagnose                   # Diagnostic système
```

## 📚 Options Globales
- `--help, -h` : Aide
- `--version, -v` : Version
- `--verbose` : Mode verbeux
- `--config <name>` : Configuration
