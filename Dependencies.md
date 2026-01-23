# 🔗 Gestion des Dépendances

Gérer les dépendances entre projets et bibliothèques.

## 🔗 Dépendances entre Projets
```python
with project("App"):
    consoleapp()
    dependson(["MyLib"])  # App dépend de MyLib
```

## 📦 Bibliothèques Externes
```python
links(["pthread", "dl", "m"])      # Libs système
libdirs(["external/lib"])          # Répertoires
links(["mylib"])                   # Lib externe
```

## 🌐 Ordre de Build
Jenga calcule automatiquement l'ordre : `Lib1 → Lib2 → App`
