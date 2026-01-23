# 📙 Tutoriel Partie 2 : Avancé

Maîtrisez les fonctionnalités avancées de Jenga : toolchains, filters, et variables.

## 🎯 Objectifs
- Utiliser plusieurs toolchains (GCC, Clang, MSVC)
- Maîtriser les filters avancés
- Utiliser les variables intégrées
- Cross-compilation

**Niveau** : Intermédiaire | **Temps** : 1h | **Prérequis** : [Tutorial Part 1](Tutorial-Part-1)

## 📖 Chapitre 7 : Toolchains

### Définir un Toolchain
```python
with workspace("MultiCompiler"):
    # Toolchain GCC
    with toolchain("gcc", "g++"):
        cppcompiler("g++")
        ccompiler("gcc")
        linker("g++")
        archiver("ar")
    
    # Toolchain Clang
    with toolchain("clang", "clang++"):
        cppcompiler("clang++")
        ccompiler("clang")
```

### Utiliser un Toolchain
```python
with project("App"):
    consoleapp()
    usetoolchain("gcc")  # Utiliser GCC
```

## 📖 Chapitre 8 : Filters Avancés

### Filters par Plateforme
```python
with filter("system:Windows"):
    links(["user32", "gdi32"])
    defines(["WIN32"])

with filter("system:Linux"):
    links(["pthread", "dl"])
```

### Filters Combinés
```python
with filter("configurations:Debug and system:Windows"):
    defines(["DEBUG_WINDOWS"])
```

## 📖 Chapitre 9 : Variables

### Variables Disponibles
- `%{cfg.buildcfg}` - Configuration (Debug/Release)
- `%{prj.name}` - Nom du projet
- `%{wks.location}` - Répertoire workspace

### Utilisation
```python
targetdir("Build/%{cfg.buildcfg}/%{prj.name}")
```

## ✅ Résumé
✅ Toolchains multiples | ✅ Filters avancés | ✅ Variables maîtrisées

**Prochain** : [Tutorial Part 3](Tutorial-Part-3)
