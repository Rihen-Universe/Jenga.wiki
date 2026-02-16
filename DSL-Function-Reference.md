## DSL-Reference

# Référence du DSL Jenga

Le DSL (Domain Specific Language) de Jenga est basé sur Python. Il utilise des context managers pour structurer la configuration.

## Context managers

### `workspace(name, location=".")`
Définit le workspace racine.

```python
with workspace("MonWorkspace"):
    configurations(["Debug", "Release"])
    targetoses([TargetOS.WINDOWS, TargetOS.LINUX])
    targetarchs([TargetArch.X86_64])
```

### `project(name)`
Définit un projet à l'intérieur du workspace.

```python
with project("MaLib"):
    staticlib()
    language("C++")
    files(["src/**.cpp"])
    includedirs(["include"])
```

### `toolchain(name, compilerFamily)`
Définit une toolchain personnalisée.

```python
with toolchain("clang-linux", "clang"):
    settarget("Linux", "x86_64", "gnu")
    ccompiler("/usr/bin/clang")
    cppcompiler("/usr/bin/clang++")
```

### `filter(expression)`
Applique des réglages conditionnellement.

```python
with filter("configurations:Debug"):
    symbols("On")
    optimize("Off")
```

### `unitest()`
Configure le framework de tests Unitest.

```python
with unitest() as u:
    u.Compile(cxxflags=["-fexceptions"])
```

### `test()`
Définit un projet de test pour le projet courant.

```python
with test():
    testfiles(["tests/**.cpp"])
```

### `include(jengaFile)`
Inclut un fichier `.jenga` externe.

```python
with include("libs/logger.jenga"):
    pass
```

## Fonctions principales

### Types de projet
- `consoleapp()` : application console
- `windowedapp()` : application fenêtrée (GUI)
- `staticlib()` : bibliothèque statique
- `sharedlib()` : bibliothèque dynamique
- `testsuite()` : suite de tests

### Langages et standards
- `language("C++")` : C, C++, Objective-C, Assembly, Rust, Zig
- `cppdialect("C++20")` : version de C++
- `cdialect("C17")` : version de C

### Fichiers et répertoires
- `files(["src/**.cpp"])` : ajoute des sources (patterns glob)
- `excludefiles(["tests/*"])` : exclut des fichiers
- `includedirs(["include"])` : répertoires d'inclusion
- `libdirs(["lib"])` : répertoires de bibliothèques
- `objdir("Build/Obj")` : répertoire des fichiers objets
- `targetdir("Build/Bin")` : répertoire de sortie
- `targetname("app")` : nom de l'exécutable

### Dépendances
- `links(["MaLib", "pthread"])` : lie des bibliothèques
- `dependson(["AutreProjet"])` : dépendances de projet
- `dependfiles(["assets/**"])` : dépendances de fichiers (ressources)

### Options de compilation
- `defines(["DEBUG", "VERSION=2"])` : définitions préprocesseur
- `cflags(["-Wall"])` : flags C
- `cxxflags(["-std=c++17"])` : flags C++
- `ldflags(["-static"])` : flags d'édition de liens
- `optimize("Speed")` : niveau d'optimisation (Off, Size, Speed, Full)
- `symbols("On")` : symboles de débogage
- `warnings("Extra")` : niveau d'avertissements

### Hooks de build
- `prebuild(["python gen.py"])` : commandes avant build
- `postbuild(["echo done"])` : commandes après build
- `prelink([...])`, `postlink([...])`

### Android
- `androidsdkpath("/path")`, `androidndkpath("/path")`
- `androidapplicationid("com.example.app")`
- `androidminsdk(21)`, `androidtargetsdk(34)`
- `androidabis(["arm64-v8a", "x86"])`
- `androidnativeactivity(True)`
- `androidkeystore("key.jks")`, `androidkeystorepass("pass")`

### iOS
- `iosbundleid("com.example.app")`
- `iosversion("1.0")`, `iosminsdk("14.0")`
- `iossigningidentity("iPhone Developer")`

### Emscripten (Web)
- `emscriptenshellfile("template.html")`
- `emscripteninitialmemory(256)`
- `emscriptencanvasid("canvas")`

### Variables d'expansion
- `%{wks.location}` : emplacement du workspace
- `%{prj.name}` : nom du projet
- `%{cfg.buildcfg}` : configuration courante (Debug, Release)
- `%{env.PATH}` : variable d'environnement
- `%{Jenga.Root}` : racine d'installation de Jenga

Exemple :
```python
targetdir("Build/Bin/%{cfg.buildcfg}")
```
