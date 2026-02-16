## Premier-Workspace

# Créer son premier workspace

Un **workspace** est le conteneur principal de vos projets. Voici comment en créer un et construire une application simple.

## 1. Créer le workspace

```bash
mkdir mon-projet
cd mon-projet
jenga workspace MonWorkspace
```

Cette commande génère un fichier `MonWorkspace.jenga` avec une structure de base.

## 2. Ajouter un projet

```bash
jenga project HelloApp --kind console --lang C++
```

Cela ajoute un projet `HelloApp` dans le fichier `.jenga`.

## 3. Écrire le code source

Créez `main.cpp` :

```cpp
#include <iostream>

int main() {
    std::cout << "Bonjour Jenga !" << std::endl;
    return 0;
}
```

## 4. Construire et exécuter

```bash
jenga build
jenga run
```

Félicitations, votre premier programme avec Jenga fonctionne !

## Structure du fichier .jenga

Voici à quoi ressemble votre fichier après les étapes précédentes :

```python
from Jenga import *

with workspace("MonWorkspace", location="."):
    configurations(["Debug", "Release"])
    targetoses([TargetOS.WINDOWS, TargetOS.LINUX, TargetOS.MACOS])
    targetarchs([TargetArch.X86_64])

    with project("HelloApp"):
        consoleapp()
        language("C++")
        files(["main.cpp"])
```

Vous pouvez maintenant modifier ce fichier pour personnaliser votre build.

---

## Commandes-CLI.md

# Commandes CLI de Jenga

## Syntaxe générale

```bash
jenga <commande> [options] [-- arguments]
```

La plupart des commandes possèdent un alias court.

## Commandes principales

| Commande          | Alias | Description |
|-------------------|-------|-------------|
| `build`           | `b`   | Compile le workspace ou un projet |
| `run`             | `r`   | Exécute l'application |
| `test`            | `t`   | Lance les tests unitaires |
| `clean`           | `c`   | Supprime les artefacts de build |
| `rebuild`         |       | Nettoie et reconstruit |
| `watch`           | `w`   | Reconstruit automatiquement à la modification |
| `info`            | `i`   | Affiche les informations du workspace |
| `gen`             |       | Génère des fichiers projet (CMake, VS, Xcode) |
| `docs`            | `d`   | Extrait la documentation depuis les sources |
| `package`         |       | Crée un package (APK, IPA, etc.) |
| `deploy`          |       | Déploie sur un appareil |
| `publish`         |       | Publie un package (NuGet, etc.) |
| `profile`         |       | Profilage de performance |
| `bench`           |       | Lance des benchmarks |
| `config`          |       | Gère la configuration globale |
| `install toolchain`|      | Installe des toolchains (Android NDK, Emscripten, Zig) |
| `workspace`       |       | Crée un workspace interactif |
| `project`         |       | Crée un projet ou un élément de code |
| `file`            |       | Ajoute des fichiers à un projet |
| `help`            | `h`   | Affiche l'aide |

## Options courantes

- `--config <Debug|Release>` : choisir la configuration
- `--platform <os-arch-env>` : spécifier la plateforme cible (ex: `Windows-x86_64`)
- `--target <projet>` : ne builder qu'un projet spécifique
- `--verbose` : afficher les commandes de compilation
- `--no-cache` : désactiver le cache
- `--no-daemon` : ne pas utiliser le daemon (build incrémental)

Exemples :

```bash
jenga build --config Release
jenga run MonApp -- --args
jenga test --project MaLib --verbose
jenga docs extract --format html
```
