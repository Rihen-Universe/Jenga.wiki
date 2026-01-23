# 📂 Gestion des Fichiers

Organiser et gérer vos fichiers sources.

## 📁 Patterns de Fichiers
```python
# Récursif
files(["src/**.cpp", "src/**.h"])

# Non-récursif
files(["src/*.cpp"])

# Spécifique
files(["src/main.cpp", "src/utils.cpp"])
```

## ❌ Exclure des Fichiers
```python
files(["src/**.cpp"])
removefiles(["src/old/*.cpp"])
```

## 📚 Includes
```python
includedirs([
    "include",
    "external/lib/include"
])
```
