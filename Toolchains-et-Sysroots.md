## Toolchains-et-Sysroots

# Toolchains et Sysroots

## Qu'est-ce qu'une toolchain ?

Une **toolchain** est un ensemble d'outils (compilateur, linker, archiveur) configurés pour une plateforme cible spécifique. Jenga détecte automatiquement les toolchains système (MSVC, GCC, Clang) mais permet aussi de définir des toolchains personnalisées.

## Définir une toolchain dans le DSL

```python
with toolchain("mon_gcc", "gcc"):
    settarget("Linux", "x86_64", "gnu")
    targettriple("x86_64-linux-gnu")
    ccompiler("/usr/bin/gcc-11")
    cppcompiler("/usr/bin/g++-11")
    linker("/usr/bin/g++")
    archiver("/usr/bin/ar")
    sysroot("/opt/sysroots/x86_64-linux-gnu")
    cflags(["-march=native"])
    cxxflags(["-std=c++17"])
```

Pour utiliser cette toolchain dans un projet :

```python
with project("MonApp"):
    usetoolchain("mon_gcc")
    # ...
```

## Toolchains pré-installées

Jenga peut installer automatiquement certaines toolchains :

```bash
jenga install toolchain list                 # Liste les toolchains disponibles
jenga install toolchain detect               # Détecte les toolchains système
jenga install toolchain install zig          # Installe Zig
jenga install toolchain install emsdk        # Installe Emscripten SDK
jenga install toolchain install android-ndk  # Installe Android NDK
```

## Gestion globale des toolchains

Les toolchains installées sont enregistrées dans la configuration globale :

```bash
jenga config toolchain add mienne toolchain.json
jenga config toolchain list
jenga config toolchain remove mienne
```

## Sysroots pour la cross-compilation

Un **sysroot** est une racine contenant les en-têtes et bibliothèques de la cible. Il est indispensable pour compiler pour une plateforme différente de l'hôte.

Déclarer un sysroot :

```bash
jenga config sysroot add rpi /opt/rpi-sysroot --os Linux --arch ARM
```

Puis l'utiliser dans la toolchain :

```python
sysroot("/opt/rpi-sysroot")
```

## Cross-compilation avec Zig

Zig est un compilateur qui intègre la cross-compilation sans configuration complexe.

```python
with toolchain("zig-linux", "clang"):
    settarget("Linux", "x86_64", "gnu")
    targettriple("x86_64-linux-gnu")
    ccompiler("zig cc")
    cppcompiler("zig c++")
    linker("zig c++")
    archiver("zig ar")
    cflags(["-target", "x86_64-linux-gnu"])
    cxxflags(["-target", "x86_64-linux-gnu"])
```

## Variables d'environnement utiles

- `ANDROID_SDK_ROOT` : chemin vers le SDK Android
- `ANDROID_NDK_HOME` : chemin vers le NDK Android
- `JAVA_HOME` : chemin vers le JDK
- `EMSDK` : chemin vers Emscripten SDK
