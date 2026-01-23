# 📦 Gestion des Projets

Guide complet pour créer et gérer des projets.

## 🎯 Types de Projets

### Console Application
```python
with project("App"):
    consoleapp()
    files(["src/**.cpp"])
```

### Static Library
```python
with project("MyLib"):
    staticlib()
    files(["lib/**.cpp"])
```

### Shared Library
```python
with project("MyDLL"):
    sharedlib()
    files(["dll/**.cpp"])
```

## 📂 Organisation des Fichiers
```python
files(["src/**.cpp"])           # Récursif
files(["src/*.cpp"])            # Non récursif
removefiles(["src/old/*.cpp"])  # Exclure
```

## 📚 Voir Aussi
- [File Management](File-Management)
- [Dependencies](Dependencies)
