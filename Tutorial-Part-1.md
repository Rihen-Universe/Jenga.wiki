# 📘 Tutoriel Partie 1 : Les Bases

Guide complet pour maîtriser les fondamentaux de Jenga Build System.

---

## 🎯 Objectifs

À la fin de ce tutoriel, vous saurez :
- ✅ Créer et configurer un workspace
- ✅ Gérer plusieurs projets
- ✅ Utiliser les configurations (Debug/Release)
- ✅ Organiser vos fichiers sources
- ✅ Gérer les dépendances entre projets

**Niveau** : Débutant  
**Temps** : 45 minutes  
**Prérequis** : [Premier Projet](First-Project) terminé

---

## 📖 Chapitre 1 : Les Workspaces

### 1.1 Qu'est-ce qu'un Workspace ?

Un **workspace** est le conteneur principal de votre projet. Il définit :
- Les configurations globales (Debug, Release, etc.)
- Les plateformes cibles (Windows, Linux, macOS, etc.)
- Les projets à compiler
- Les paramètres partagés

**Un fichier .jenga = Un workspace**

### 1.2 Créer un Workspace

```python
# Syntaxe de base
with workspace("MonWorkspace"):
    # Configuration du workspace
    pass
```

### 1.3 Configurations du Workspace

```python
with workspace("MyApp"):
    # Configurations disponibles
    configurations(["Debug", "Release"])
    
    # Plateformes cibles
    platforms(["Windows", "Linux", "MacOS"])
    
    # Projet de démarrage par défaut
    startproject("MainApp")
```

**Explications** :
- \`configurations\` : Profils de build (Debug a des symboles, Release est optimisé)
- \`platforms\` : OS supportés
- \`startproject\` : Projet lancé par défaut avec \`jenga run\`

### 1.4 Exemple Complet

```python
with workspace("GameEngine"):
    # Nom du workspace
    # Utilisé pour l'organisation et les outputs
    
    configurations(["Debug", "Release", "Shipping"])
    platforms(["Windows", "Linux", "MacOS", "Android"])
    
    # Projet principal
    startproject("Game")
    
    # Répertoire de sortie global
    location(".")
```

---

## 📦 Chapitre 2 : Les Projets

### 2.1 Types de Projets

Jenga supporte plusieurs types de projets :

| Type | Fonction | Description |
|------|----------|-------------|
| Console App | \`consoleapp()\` | Application en ligne de commande |
| Windowed App | \`windowedapp()\` | Application avec fenêtre |
| Static Library | \`staticlib()\` | Bibliothèque statique (.lib/.a) |
| Shared Library | \`sharedlib()\` | Bibliothèque dynamique (.dll/.so) |
| Android App | \`androidapp()\` | Application Android |
| iOS App | \`iosapp()\` | Application iOS |

### 2.2 Créer un Projet Simple

```python
with workspace("MyApp"):
    configurations(["Debug", "Release"])
    
    # Définir un projet
    with project("App"):
        consoleapp()            # Type
        language("C++")         # Langage
        cppdialect("C++17")     # Standard
        
        files(["src/**.cpp"])   # Fichiers sources
        includedirs(["include"]) # Headers
```

### 2.3 Propriétés Essentielles

```python
with project("MyProject"):
    consoleapp()
    
    # Nom de l'exécutable
    targetname("MyApp")
    
    # Répertoire de sortie
    targetdir("Build/Bin/%{cfg.buildcfg}")
    
    # Répertoire des objets (.o/.obj)
    objdir("Build/Obj/%{cfg.buildcfg}/%{prj.name}")
    
    # Emplacement du projet
    location("MyProject")
```

---

## 🎯 Chapitre 3 : Configurations

### 3.1 Debug vs Release

```python
with workspace("MyApp"):
    configurations(["Debug", "Release"])
    
    with project("App"):
        consoleapp()
        files(["src/**.cpp"])
        
        # Configuration Debug
        with filter("configurations:Debug"):
            defines(["DEBUG", "_DEBUG"])
            optimize("Off")
            symbols("On")
        
        # Configuration Release
        with filter("configurations:Release"):
            defines(["NDEBUG"])
            optimize("Full")
            symbols("Off")
```

**Différences** :
- **Debug** : Pas d'optimisation, symboles de debug, defines DEBUG
- **Release** : Optimisation maximale, pas de symboles, defines NDEBUG

### 3.2 Configurations Personnalisées

```python
with workspace("Game"):
    configurations(["Debug", "Release", "Shipping", "Profile"])
    
    with project("Game"):
        consoleapp()
        
        with filter("configurations:Debug"):
            defines(["DEBUG", "ENABLE_LOGGING"])
            optimize("Off")
        
        with filter("configurations:Release"):
            defines(["NDEBUG"])
            optimize("Speed")
        
        with filter("configurations:Shipping"):
            defines(["NDEBUG", "SHIPPING"])
            optimize("Full")
        
        with filter("configurations:Profile"):
            defines(["NDEBUG", "ENABLE_PROFILING"])
            optimize("Speed")
            symbols("On")
```

---

## 📂 Chapitre 4 : Gestion des Fichiers

### 4.1 Patterns de Fichiers

```python
# Tous les .cpp dans src/ (récursif)
files(["src/**.cpp"])

# Tous les .cpp dans src/ (non récursif)
files(["src/*.cpp"])

# Fichiers spécifiques
files([
    "src/main.cpp",
    "src/utils.cpp"
])

# Plusieurs patterns
files([
    "src/**.cpp",
    "src/**.c",
    "include/**.h"
])
```

### 4.2 Exclure des Fichiers

```python
# Inclure tous sauf certains
files(["src/**.cpp"])
removefiles(["src/old/*.cpp"])

# Ou utiliser un pattern négatif
files([
    "src/**.cpp",
    "!src/old/*.cpp"
])
```

### 4.3 Includes et Links

```python
with project("MyLib"):
    staticlib()
    
    # Répertoires d'includes
    includedirs([
        "include",
        "external/glm",
        "/usr/local/include"
    ])
    
    # Bibliothèques à lier
    links([
        "pthread",
        "dl",
        "m"
    ])
    
    # Répertoires de bibliothèques
    libdirs([
        "lib",
        "/usr/local/lib"
    ])
```

---

## 🔗 Chapitre 5 : Dépendances

### 5.1 Dépendances entre Projets

```python
with workspace("MultiProject"):
    
    # Bibliothèque Math
    with project("Math"):
        staticlib()
        files(["Math/**.cpp"])
        includedirs(["Math/include"])
    
    # Bibliothèque Physics (dépend de Math)
    with project("Physics"):
        staticlib()
        files(["Physics/**.cpp"])
        includedirs(["Physics/include"])
        
        # Dépendance
        dependson(["Math"])
        includedirs(["Math/include"])
    
    # Application (dépend de Physics et Math)
    with project("Game"):
        consoleapp()
        files(["Game/**.cpp"])
        
        # Dépendances automatiques
        dependson(["Physics", "Math"])
        includedirs([
            "Physics/include",
            "Math/include"
        ])
```

**Ordre de build automatique** : Math → Physics → Game

### 5.2 Dépendances Externes

```python
with project("App"):
    consoleapp()
    
    # Bibliothèques système
    links(["pthread", "dl"])
    
    # Bibliothèques personnalisées
    libdirs(["external/lib"])
    links(["mylib"])
```

---

## 🎨 Chapitre 6 : Exemple Complet

### Projet Multi-Bibliothèques

```python
with workspace("GameEngine"):
    configurations(["Debug", "Release"])
    platforms(["Windows", "Linux", "MacOS"])
    startproject("Game")
    
    # Core Engine
    with project("Core"):
        staticlib()
        language("C++")
        cppdialect("C++17")
        
        location("Core")
        files(["src/**.cpp"])
        includedirs(["include"])
        
        targetdir("Build/Lib/%{cfg.buildcfg}")
    
    # Renderer
    with project("Renderer"):
        staticlib()
        
        location("Renderer")
        files(["src/**.cpp"])
        includedirs(["include", "../Core/include"])
        
        dependson(["Core"])
        targetdir("Build/Lib/%{cfg.buildcfg}")
    
    # Physics
    with project("Physics"):
        staticlib()
        
        location("Physics")
        files(["src/**.cpp"])
        includedirs(["include", "../Core/include"])
        
        dependson(["Core"])
        targetdir("Build/Lib/%{cfg.buildcfg}")
    
    # Game
    with project("Game"):
        consoleapp()
        
        location("Game")
        files(["src/**.cpp"])
        includedirs([
            "include",
            "../Core/include",
            "../Renderer/include",
            "../Physics/include"
        ])
        
        dependson(["Core", "Renderer", "Physics"])
        targetdir("Build/Bin/%{cfg.buildcfg}")
```

**Structure** :
```
GameEngine/
├── gameengine.jenga
├── Core/
│   ├── include/
│   └── src/
├── Renderer/
│   ├── include/
│   └── src/
├── Physics/
│   ├── include/
│   └── src/
├── Game/
│   ├── include/
│   └── src/
└── Build/
    ├── Lib/
    └── Bin/
```

---

## ✅ Exercices Pratiques

### Exercice 1 : Workspace Simple
Créez un workspace avec 2 projets :
- MathLib (static library)
- Calculator (console app qui utilise MathLib)

### Exercice 2 : Configurations
Ajoutez une configuration "Profile" avec :
- Optimisation moyenne
- Symboles de debug activés
- Define PROFILING_ENABLED

### Exercice 3 : Multi-Projets
Créez 3 projets avec dépendances :
- Utils (static lib)
- Network (static lib, dépend de Utils)
- Server (console app, dépend de Network et Utils)

---

## 📚 Résumé

Vous avez appris :
- ✅ Créer et configurer des workspaces
- ✅ Définir plusieurs types de projets
- ✅ Utiliser les configurations Debug/Release
- ✅ Gérer les fichiers avec patterns
- ✅ Configurer les dépendances entre projets

---

## 🎯 Prochaines Étapes

- [📙 Tutoriel Partie 2 : Avancé](Tutorial-Part-2) - Toolchains, Filters, Variables
- [📦 Gestion des Projets](Project-Management) - Guide complet des projets
- [⚙️ Configuration Workspace](Workspace-Configuration) - Options avancées

---

**Temps passé** : ~45 minutes  
**Niveau** : ✅ Bases maîtrisées  
**Prochain niveau** : [Tutoriel Partie 2](Tutorial-Part-2)
