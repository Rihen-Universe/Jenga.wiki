# 📚 Référence API Complète

Documentation de toutes les fonctions API de Jenga.

## 🏢 Workspace Functions

### workspace(name)
Crée un workspace.
```python
with workspace("MyApp"):
    pass
```

### configurations(list)
Définit les configurations.
```python
configurations(["Debug", "Release"])
```

### platforms(list)
Définit les plateformes.
```python
platforms(["Windows", "Linux", "macOS"])
```

### startproject(name)
Projet de démarrage.
```python
startproject("MainApp")
```

## 📦 Project Functions

### project(name)
Crée un projet.
```python
with project("MyProject"):
    pass
```

### consoleapp()
Application console.

### windowedapp()
Application fenêtrée.

### staticlib()
Bibliothèque statique.

### sharedlib()
Bibliothèque partagée.

### androidapp()
Application Android.

### iosapp()
Application iOS.

## 📂 File Functions

### files(list)
Fichiers sources.
```python
files(["src/**.cpp"])
```

### removefiles(list)
Exclure fichiers.

### includedirs(list)
Répertoires d'includes.

### links(list)
Bibliothèques à lier.

### libdirs(list)
Répertoires de bibliothèques.

## ⚙️ Configuration Functions

### language(lang)
Langage (C, C++).

### cppdialect(std)
Standard C++ ("C++11", "C++14", "C++17", "C++20").

### optimize(level)
Optimisation ("Off", "Size", "Speed", "Full").

### symbols(onoff)
Symboles de debug ("On", "Off").

### defines(list)
Defines du preprocesseur.

## 🔨 Toolchain Functions

### toolchain(name, compiler)
Créer un toolchain.

### cppcompiler(path)
Compilateur C++.

### ccompiler(path)
Compilateur C.

### linker(path)
Linker.

### archiver(path)
Archiver.

## 🎯 Filter Functions

### filter(expression)
Appliquer des settings conditionnels.
```python
with filter("configurations:Debug"):
    symbols("On")
```

## 🔗 Dependency Functions

### dependson(list)
Dépendances de projets.

### include(file, [projects])
Inclure projets externes.

## 📚 Voir Aussi
- [Variables](Built-in-Variables)
- [CLI Commands](CLI-Commands)
- [Examples](Examples)
