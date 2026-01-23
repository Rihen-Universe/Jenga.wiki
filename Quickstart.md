<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 Guide de Démarrage Rapide</h1>
<p>Créez votre première application avec Jenga en <strong>5 minutes</strong> !</p>
<hr>
<h2>📋 Prérequis</h2>
<ul>
<li>✅ Jenga installé (<a href="https://github.com/RihenUniverse/Jenga/wiki/Installation">Guide d'Installation</a>)</li>
<li>✅ Compilateur C++ (GCC, Clang, ou MSVC)</li>
<li>✅ Éditeur de texte</li>
</ul>
<hr>
<h2>🎯 Étape 1 : Créer un Projet</h2>
<h3>1.1 Créer le Répertoire</h3>
<pre><code class="language-bash">mkdir mon_projet
cd mon_projet
</code></pre>
<h3>1.2 Créer le Fichier de Configuration</h3>
<p>Créer <code>mon_projet.jenga</code> :</p>
<pre><code class="language-python">with workspace("MonProjet"):
    configurations(["Debug", "Release"])
    
    with project("App"):
        consoleapp()
        language("C++")
        
        files(["src/**.cpp"])
        includedirs(["include"])
</code></pre>
<h3>1.3 Créer le Code Source</h3>
<pre><code class="language-bash">mkdir -p src
</code></pre>
<p>Créer <code>src/main.cpp</code> :</p>
<pre><code class="language-cpp">#include &lt;iostream&gt;

int main() {
    std::cout &lt;&lt; "Hello from Jenga!" &lt;&lt; std::endl;
    return 0;
}
</code></pre>
<hr>
<h2>🔨 Étape 2 : Build</h2>
<pre><code class="language-bash">jenga build
</code></pre>
<p><strong>Sortie</strong> :</p>
<pre><code>╔══════════════════════════════════════╗
║     Jenga Build System v1.0.2       ║
╚══════════════════════════════════════╝

✓ Workspace 'MonProjet' loaded
Building project: App
ℹ Found 1 source file(s)
✓   [1/1] Compiled: main.cpp
ℹ Linking...
✓ Built: Build/Bin/Debug/App.exe

✓ Build completed successfully
</code></pre>
<hr>
<h2>▶️ Étape 3 : Exécuter</h2>
<pre><code class="language-bash">jenga run --project App
</code></pre>
<p><strong>Sortie</strong> :</p>
<pre><code>Hello from Jenga!
</code></pre>
<hr>
<h2>🎉 Félicitations !</h2>
<p>Vous avez créé votre première application avec Jenga !</p>
<hr>
<h2>📚 Prochaines Étapes</h2>
<h3>Améliorez Votre Projet</h3>
<h4>Ajouter plusieurs fichiers</h4>
<pre><code class="language-python">with workspace("MonProjet"):
    with project("App"):
        consoleapp()
        
        files([
            "src/main.cpp",
            "src/utils.cpp",
            "src/math.cpp"
        ])
        
        includedirs(["include"])
</code></pre>
<h4>Ajouter des configurations</h4>
<pre><code class="language-python">with workspace("MonProjet"):
    configurations(["Debug", "Release"])
    
    with project("App"):
        consoleapp()
        files(["src/**.cpp"])
        
        # Debug
        with filter("configurations:Debug"):
            defines(["DEBUG"])
            optimize("Off")
            symbols("On")
        
        # Release
        with filter("configurations:Release"):
            defines(["NDEBUG"])
            optimize("Full")
            symbols("Off")
</code></pre>
<h4>Créer une bibliothèque</h4>
<pre><code class="language-python">with workspace("MonProjet"):
    
    # Bibliothèque
    with project("MathLib"):
        staticlib()
        files(["lib/math.cpp"])
        includedirs(["lib/include"])
    
    # Application
    with project("App"):
        consoleapp()
        files(["src/main.cpp"])
        
        # Utiliser la bibliothèque
        dependson(["MathLib"])
        includedirs(["lib/include"])
</code></pre>
<hr>
<h2>📖 Guides Détaillés</h2>
<ul>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Tutorial-Part-1">📘 Tutoriel Partie 1 : Bases</a></li>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Project-Management">📦 Gestion des Projets</a></li>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Toolchains">🔨 Toolchains</a></li>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Unit-Testing">🧪 Tests Unitaires</a></li>
</ul>
<hr>
<h2>💡 Exemples Rapides</h2>
<h3>Application Console Simple</h3>
<pre><code class="language-python"># simple.jenga
with workspace("Simple"):
    with project("Hello"):
        consoleapp()
        language("C++")
        cppdialect("C++17")
        files(["main.cpp"])
</code></pre>
<pre><code class="language-cpp">// main.cpp
#include &lt;iostream&gt;
int main() {
    std::cout &lt;&lt; "Simple app!" &lt;&lt; std::endl;
    return 0;
}
</code></pre>
<p><strong>Build &amp; Run</strong> :</p>
<pre><code class="language-bash">jenga build &amp;&amp; jenga run
</code></pre>
<hr>
<h3>Application avec Bibliothèque</h3>
<pre><code class="language-python"># lib_example.jenga
with workspace("LibExample"):
    
    # Lib
    with project("MyLib"):
        staticlib()
        files(["lib/mylib.cpp"])
        includedirs(["lib"])
    
    # App
    with project("App"):
        consoleapp()
        files(["main.cpp"])
        dependson(["MyLib"])
        includedirs(["lib"])
</code></pre>
<pre><code class="language-cpp">// lib/mylib.h
#pragma once
void sayHello();

// lib/mylib.cpp
#include "mylib.h"
#include &lt;iostream&gt;
void sayHello() {
    std::cout &lt;&lt; "Hello from lib!" &lt;&lt; std::endl;
}

// main.cpp
#include "mylib.h"
int main() {
    sayHello();
    return 0;
}
</code></pre>
<hr>
<h3>Multi-Platform</h3>
<pre><code class="language-python">with workspace("MultiPlatform"):
    configurations(["Debug", "Release"])
    platforms(["Windows", "Linux", "MacOS"])
    
    with project("App"):
        consoleapp()
        files(["src/**.cpp"])
        
        with filter("system:Windows"):
            defines(["PLATFORM_WINDOWS"])
            links(["user32", "gdi32"])
        
        with filter("system:Linux"):
            defines(["PLATFORM_LINUX"])
            links(["pthread", "dl"])
        
        with filter("system:MacOS"):
            defines(["PLATFORM_MACOS"])
</code></pre>
<hr>
<h2>🔧 Commandes Essentielles</h2>

Commande | Description
-- | --
jenga build | Compiler le projet
jenga rebuild | Recompiler tout
jenga clean | Nettoyer les builds
jenga run | Exécuter l'app
jenga gen | Générer les fichiers de projet
jenga info | Informations sur le projet
jenga diagnose | Diagnostiquer le système


<hr>
<h2>❓ FAQ Rapide</h2>
<p><strong>Q: Comment compiler en Release ?</strong></p>
<pre><code class="language-bash">jenga build --config Release
</code></pre>
<p><strong>Q: Comment changer de toolchain ?</strong></p>
<pre><code class="language-python">with toolchain("gcc", "g++"):
    cppcompiler("g++")

with project("App"):
    consoleapp()
    usetoolchain("gcc")
</code></pre>
<p><strong>Q: Comment ajouter des includes ?</strong></p>
<pre><code class="language-python">includedirs([
    "include",
    "external/lib/include",
    "/usr/local/include"
])
</code></pre>
<p><strong>Q: Comment lier des bibliothèques système ?</strong></p>
<pre><code class="language-python">links([
    "pthread",    # Linux
    "GL",         # OpenGL
    "user32"      # Windows
])
</code></pre>
<hr>
<h2>🐛 Problèmes Courants</h2>
<h3>Compiler non trouvé</h3>
<pre><code class="language-bash"># Vérifier les compilateurs disponibles
jenga diagnose
</code></pre>
<h3>Fichiers sources non trouvés</h3>
<pre><code class="language-python"># Utiliser des patterns
files(["src/**.cpp"])          # Tous les .cpp dans src/
files(["src/**/*.cpp"])        # Récursif
files(["src/main.cpp"])        # Fichier spécifique
</code></pre>
<h3>Erreur de linkage</h3>
<pre><code class="language-python"># Vérifier les dépendances
with project("App"):
    consoleapp()
    files(["main.cpp"])
    
    # Ajouter les dépendances manquantes
    dependson(["MyLib"])
    links(["pthread"])
</code></pre>
<hr>
<h2>🎯 Prochaine Étape</h2>
<p>Maintenant que vous maîtrisez les bases, explorez :</p>
<ul>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Tutorial-Part-1">📘 Tutoriel Complet Partie 1</a></li>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/First-Project">📦 Créer Votre Premier Projet</a></li>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Workspace-Configuration">🔨 Configuration Avancée</a></li>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Examples">📚 Galerie d'Exemples</a></li>
</ul>
<hr>
<p><strong>Besoin d'aide ?</strong> → <a href="https://github.com/RihenUniverse/Jenga/wiki/Troubleshooting">Troubleshooting</a> | <a href="https://github.com/RihenUniverse/Jenga/wiki/FAQ">FAQ</a> | <a href="https://github.com/RihenUniverse/Jenga/wiki/API-Reference">API Reference</a></p></body></html><!--EndFragment-->
</body>
</html># 🚀 Guide de Démarrage Rapide

Créez votre première application avec Jenga en **5 minutes** !

---

## 📋 Prérequis

- ✅ Jenga installé ([[Guide d'Installation](https://github.com/RihenUniverse/Jenga/wiki/Installation)](Installation))
- ✅ Compilateur C++ (GCC, Clang, ou MSVC)
- ✅ Éditeur de texte

---

## 🎯 Étape 1 : Créer un Projet

### 1.1 Créer le Répertoire

```bash
mkdir mon_projet
cd mon_projet
```

### 1.2 Créer le Fichier de Configuration

Créer `mon_projet.jenga` :

```python
with workspace("MonProjet"):
    configurations(["Debug", "Release"])
    
    with project("App"):
        consoleapp()
        language("C++")
        
        files(["src/**.cpp"])
        includedirs(["include"])
```

### 1.3 Créer le Code Source

```bash
mkdir -p src
```

Créer `src/main.cpp` :

```cpp
#include <iostream>

int main() {
    std::cout << "Hello from Jenga!" << std::endl;
    return 0;
}
```

---

## 🔨 Étape 2 : Build

```bash
jenga build
```

**Sortie** :
```
╔══════════════════════════════════════╗
║     Jenga Build System v1.0.2       ║
╚══════════════════════════════════════╝

✓ Workspace 'MonProjet' loaded
Building project: App
ℹ Found 1 source file(s)
✓   [1/1] Compiled: main.cpp
ℹ Linking...
✓ Built: Build/Bin/Debug/App.exe

✓ Build completed successfully
```

---

## ▶️ Étape 3 : Exécuter

```bash
jenga run --project App
```

**Sortie** :
```
Hello from Jenga!
```

---

## 🎉 Félicitations !

Vous avez créé votre première application avec Jenga !

---

## 📚 Prochaines Étapes

### Améliorez Votre Projet

#### Ajouter plusieurs fichiers

```python
with workspace("MonProjet"):
    with project("App"):
        consoleapp()
        
        files([
            "src/main.cpp",
            "src/utils.cpp",
            "src/math.cpp"
        ])
        
        includedirs(["include"])
```

#### Ajouter des configurations

```python
with workspace("MonProjet"):
    configurations(["Debug", "Release"])
    
    with project("App"):
        consoleapp()
        files(["src/**.cpp"])
        
        # Debug
        with filter("configurations:Debug"):
            defines(["DEBUG"])
            optimize("Off")
            symbols("On")
        
        # Release
        with filter("configurations:Release"):
            defines(["NDEBUG"])
            optimize("Full")
            symbols("Off")
```

#### Créer une bibliothèque

```python
with workspace("MonProjet"):
    
    # Bibliothèque
    with project("MathLib"):
        staticlib()
        files(["lib/math.cpp"])
        includedirs(["lib/include"])
    
    # Application
    with project("App"):
        consoleapp()
        files(["src/main.cpp"])
        
        # Utiliser la bibliothèque
        dependson(["MathLib"])
        includedirs(["lib/include"])
```

---

## 📖 Guides Détaillés

- [[📘 Tutoriel Partie 1 : Bases](https://github.com/RihenUniverse/Jenga/wiki/Tutorial-Part-1)](Tutorial-Part-1)
- [[📦 Gestion des Projets](https://github.com/RihenUniverse/Jenga/wiki/Project-Management)](Project-Management)
- [[🔨 Toolchains](https://github.com/RihenUniverse/Jenga/wiki/Toolchains)](Toolchains)
- [[🧪 Tests Unitaires](https://github.com/RihenUniverse/Jenga/wiki/Unit-Testing)](Unit-Testing)

---

## 💡 Exemples Rapides

### Application Console Simple

```python
# simple.jenga
with workspace("Simple"):
    with project("Hello"):
        consoleapp()
        language("C++")
        cppdialect("C++17")
        files(["main.cpp"])
```

```cpp
// main.cpp
#include <iostream>
int main() {
    std::cout << "Simple app!" << std::endl;
    return 0;
}
```

**Build & Run** :
```bash
jenga build && jenga run
```

---

### Application avec Bibliothèque

```python
# lib_example.jenga
with workspace("LibExample"):
    
    # Lib
    with project("MyLib"):
        staticlib()
        files(["lib/mylib.cpp"])
        includedirs(["lib"])
    
    # App
    with project("App"):
        consoleapp()
        files(["main.cpp"])
        dependson(["MyLib"])
        includedirs(["lib"])
```

```cpp
// lib/mylib.h
#pragma once
void sayHello();

// lib/mylib.cpp
#include "mylib.h"
#include <iostream>
void sayHello() {
    std::cout << "Hello from lib!" << std::endl;
}

// main.cpp
#include "mylib.h"
int main() {
    sayHello();
    return 0;
}
```

---

### Multi-Platform

```python
with workspace("MultiPlatform"):
    configurations(["Debug", "Release"])
    platforms(["Windows", "Linux", "MacOS"])
    
    with project("App"):
        consoleapp()
        files(["src/**.cpp"])
        
        with filter("system:Windows"):
            defines(["PLATFORM_WINDOWS"])
            links(["user32", "gdi32"])
        
        with filter("system:Linux"):
            defines(["PLATFORM_LINUX"])
            links(["pthread", "dl"])
        
        with filter("system:MacOS"):
            defines(["PLATFORM_MACOS"])
```

---

## 🔧 Commandes Essentielles

| Commande | Description |
|----------|-------------|
| `jenga build` | Compiler le projet |
| `jenga rebuild` | Recompiler tout |
| `jenga clean` | Nettoyer les builds |
| `jenga run` | Exécuter l'app |
| `jenga gen` | Générer les fichiers de projet |
| `jenga info` | Informations sur le projet |
| `jenga diagnose` | Diagnostiquer le système |

---

## ❓ FAQ Rapide

**Q: Comment compiler en Release ?**
```bash
jenga build --config Release
```

**Q: Comment changer de toolchain ?**
```python
with toolchain("gcc", "g++"):
    cppcompiler("g++")

with project("App"):
    consoleapp()
    usetoolchain("gcc")
```

**Q: Comment ajouter des includes ?**
```python
includedirs([
    "include",
    "external/lib/include",
    "/usr/local/include"
])
```

**Q: Comment lier des bibliothèques système ?**
```python
links([
    "pthread",    # Linux
    "GL",         # OpenGL
    "user32"      # Windows
])
```

---

## 🐛 Problèmes Courants

### Compiler non trouvé

```bash
# Vérifier les compilateurs disponibles
jenga diagnose
```

### Fichiers sources non trouvés

```python
# Utiliser des patterns
files(["src/**.cpp"])          # Tous les .cpp dans src/
files(["src/**/*.cpp"])        # Récursif
files(["src/main.cpp"])        # Fichier spécifique
```

### Erreur de linkage

```python
# Vérifier les dépendances
with project("App"):
    consoleapp()
    files(["main.cpp"])
    
    # Ajouter les dépendances manquantes
    dependson(["MyLib"])
    links(["pthread"])
```

---

## 🎯 Prochaine Étape

Maintenant que vous maîtrisez les bases, explorez :

- [[📘 Tutoriel Complet Partie 1](https://github.com/RihenUniverse/Jenga/wiki/Tutorial-Part-1)](Tutorial-Part-1)
- [[📦 Créer Votre Premier Projet](https://github.com/RihenUniverse/Jenga/wiki/First-Project)](First-Project)
- [[🔨 Configuration Avancée](https://github.com/RihenUniverse/Jenga/wiki/Workspace-Configuration)](Workspace-Configuration)
- [[📚 Galerie d'Exemples](https://github.com/RihenUniverse/Jenga/wiki/Examples)](Examples)

---

**Besoin d'aide ?** → [[Troubleshooting](https://github.com/RihenUniverse/Jenga/wiki/Troubleshooting)](Troubleshooting) | [[FAQ](https://github.com/RihenUniverse/Jenga/wiki/FAQ)](FAQ) | [[API Reference](https://github.com/RihenUniverse/Jenga/wiki/API-Reference)](API-Reference)