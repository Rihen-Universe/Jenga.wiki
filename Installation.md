<html>
<body>
<!--StartFragment--><html><head></head><body><h1>💾 Installation de Jenga Build System</h1>
<p>Ce guide couvre toutes les méthodes d'installation de Jenga.</p>
<hr>
<h2>📋 Prérequis</h2>
<h3>Systèmes d'Exploitation Supportés</h3>
<ul>
<li>✅ Windows 10/11</li>
<li>✅ Linux (Ubuntu 20.04+, Debian, Fedora, Arch)</li>
<li>✅ macOS 10.15+</li>
</ul>
<h3>Dépendances Requises</h3>
<ul>
<li><strong>Python</strong> 3.7 ou supérieur</li>
<li><strong>pip</strong> (gestionnaire de paquets Python)</li>
<li><strong>Compilateur C++</strong> (au moins un) :
<ul>
<li>Windows : MSVC (Visual Studio), MinGW, ou Clang</li>
<li>Linux : GCC, Clang</li>
<li>macOS : Clang (Xcode Command Line Tools)</li>
</ul>
</li>
</ul>
<h3>Dépendances Optionnelles</h3>
<ul>
<li><strong>Android NDK</strong> (pour Android)</li>
<li><strong>Xcode</strong> (pour iOS, macOS uniquement)</li>
<li><strong>Emscripten</strong> (pour WebAssembly)</li>
<li><strong>Git</strong> (recommandé)</li>
</ul>
<hr>
<h2>🚀 Méthode 1 : Installation via pip (Recommandé)</h2>
<h3>Installation Globale</h3>
<pre><code class="language-bash">pip install jenga-build-system
</code></pre>
<h3>Installation pour l'utilisateur courant</h3>
<pre><code class="language-bash">pip install --user jenga-build-system
</code></pre>
<h3>Vérification</h3>
<pre><code class="language-bash">jenga --version
</code></pre>
<p><strong>Sortie attendue</strong> :</p>
<pre><code>Jenga Build System v1.0.2
</code></pre>
<hr>
<h2>📦 Méthode 2 : Installation depuis le code source</h2>
<h3>1. Cloner le repository</h3>
<pre><code class="language-bash">git clone https://github.com/votre-repo/jenga.git
cd jenga
</code></pre>
<h3>2. Installer en mode développement</h3>
<pre><code class="language-bash">pip install -e .
</code></pre>
<p><strong>Avantage</strong> : Les modifications du code sont immédiatement effectives.</p>
<h3>3. Ou installer normalement</h3>
<pre><code class="language-bash">pip install .
</code></pre>
<h3>4. Vérifier l'installation</h3>
<pre><code class="language-bash">jenga --version
</code></pre>
<hr>
<h2>💿 Méthode 3 : Installation depuis le wheel (.whl)</h2>
<h3>1. Télécharger le wheel</h3>
<p>Téléchargez <code>jenga_build_system-1.0.2-py3-none-any.whl</code> depuis la <a href="https://github.com/votre-repo/jenga/releases">page des releases</a>.</p>
<h3>2. Installer</h3>
<pre><code class="language-bash">pip install jenga_build_system-1.0.2-py3-none-any.whl
</code></pre>
<hr>
<h2>📂 Méthode 4 : Installation portable (sans pip)</h2>
<h3>1. Télécharger l'archive source</h3>
<p>Téléchargez <code>JengaSource.zip</code> et extrayez-le.</p>
<h3>2. Ajouter au PATH</h3>
<h4>Windows (PowerShell)</h4>
<pre><code class="language-powershell">$env:PATH += ";C:\path\to\jenga"
</code></pre>
<h4>Linux/macOS (Bash)</h4>
<pre><code class="language-bash">export PATH="/path/to/jenga:$PATH"
</code></pre>
<h3>3. Utiliser les scripts wrapper</h3>
<pre><code class="language-bash"># Windows
jenga.bat build

# Linux/macOS
./jenga.sh build
</code></pre>
<hr>
<h2>🔧 Configuration Post-Installation</h2>
<h3>1. Vérifier les compilateurs</h3>
<pre><code class="language-bash">jenga diagnose
</code></pre>
<p><strong>Sortie</strong> :</p>
<pre><code>============================================================
  Compilers
============================================================
✓ GCC C++ Compiler (Linux/MinGW)
  Path: /usr/bin/g++
✓ Clang C++ Compiler
  Path: /usr/bin/clang++
✓ MSVC C++ Compiler (Windows)
  Path: C:\Program Files\...\cl.exe
</code></pre>
<h3>2. Configurer les variables d'environnement (optionnel)</h3>
<h4>JENGA_HOME</h4>
<pre><code class="language-bash"># Linux/macOS
export JENGA_HOME="/usr/local/jenga"

# Windows
setx JENGA_HOME "C:\Program Files\Jenga"
</code></pre>
<h4>JENGA_CACHE_DIR</h4>
<pre><code class="language-bash"># Changer le répertoire de cache
export JENGA_CACHE_DIR="$HOME/.jenga_cache"
</code></pre>
<hr>
<h2>🪟 Installation sur Windows</h2>
<h3>Option 1 : MSVC (Visual Studio)</h3>
<ol>
<li>
<p><strong>Installer Visual Studio 2019/2022</strong></p>
<ul>
<li>Télécharger depuis <a href="https://visualstudio.microsoft.com/">visualstudio.microsoft.com</a></li>
<li>Sélectionner "Desktop development with C++"</li>
</ul>
</li>
<li>
<p><strong>Installer Jenga</strong></p>
<pre><code class="language-powershell">pip install jenga-build-system
</code></pre>
</li>
<li>
<p><strong>Utiliser Developer Command Prompt</strong></p>
<ul>
<li>Ouvrir "Developer Command Prompt for VS"</li>
<li>Ou appeler <code>vcvarsall.bat</code> :
<pre><code class="language-powershell">"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" x64
</code></pre></li>
</ul>
</li>
<li>
<p><strong>Tester</strong></p>
<pre><code class="language-powershell">jenga --version
</code></pre>
</li>
</ol>
<h3>Option 2 : MinGW-w64</h3>
<ol>
<li>
<p><strong>Installer MinGW via MSYS2</strong></p>
<ul>
<li>Télécharger <a href="https://www.msys2.org/">MSYS2</a></li>
<li>Installer GCC :
<pre><code class="language-bash">pacman -S mingw-w64-ucrt-x86_64-gcc
</code></pre></li>
</ul>
</li>
<li>
<p><strong>Ajouter au PATH</strong></p>
<pre><code class="language-powershell">$env:PATH += ";C:\msys64\ucrt64\bin"
</code></pre>
</li>
<li>
<p><strong>Installer Jenga</strong></p>
<pre><code class="language-powershell">pip install jenga-build-system
</code></pre>
</li>
</ol>
<h3>Option 3 : Clang sur Windows</h3>
<ol>
<li>
<p><strong>Installer LLVM</strong></p>
<ul>
<li>Télécharger depuis <a href="https://llvm.org/">llvm.org</a></li>
<li>Ou via chocolatey : <code>choco install llvm</code></li>
</ul>
</li>
<li>
<p><strong>Installer Jenga</strong></p>
<pre><code class="language-powershell">pip install jenga-build-system
</code></pre>
</li>
</ol>
<hr>
<h2>🐧 Installation sur Linux</h2>
<h3>Ubuntu/Debian</h3>
<pre><code class="language-bash"># Installer les dépendances
sudo apt update
sudo apt install build-essential python3 python3-pip

# Installer Jenga
pip3 install jenga-build-system

# Vérifier
jenga --version
</code></pre>
<h3>Fedora/RHEL</h3>
<pre><code class="language-bash"># Installer les dépendances
sudo dnf install gcc-c++ python3 python3-pip

# Installer Jenga
pip3 install jenga-build-system
</code></pre>
<h3>Arch Linux</h3>
<pre><code class="language-bash"># Installer les dépendances
sudo pacman -S base-devel python python-pip

# Installer Jenga
pip install jenga-build-system
</code></pre>
<hr>
<h2>🍎 Installation sur macOS</h2>
<h3>Via Homebrew (Recommandé)</h3>
<pre><code class="language-bash"># Installer les outils de développement
xcode-select --install

# Installer Python
brew install python3

# Installer Jenga
pip3 install jenga-build-system

# Vérifier
jenga --version
</code></pre>
<h3>Sans Homebrew</h3>
<pre><code class="language-bash"># Installer Xcode Command Line Tools
xcode-select --install

# Installer Jenga
pip3 install jenga-build-system
</code></pre>
<hr>
<h2>🤖 Installation des Outils de Cross-Compilation</h2>
<h3>Android NDK</h3>
<ol>
<li>
<p><strong>Télécharger Android NDK</strong></p>
<ul>
<li>Via <a href="https://developer.android.com/studio">Android Studio</a></li>
<li>Ou téléchargement direct : <a href="https://developer.android.com/ndk/downloads">NDK Downloads</a></li>
</ul>
</li>
<li>
<p><strong>Configurer ANDROID_NDK_HOME</strong></p>
<pre><code class="language-bash">export ANDROID_NDK_HOME="/path/to/ndk"
</code></pre>
</li>
<li>
<p><strong>Vérifier</strong></p>
<pre><code class="language-bash">jenga diagnose
</code></pre>
</li>
</ol>
<h3>Emscripten (WebAssembly)</h3>
<ol>
<li>
<p><strong>Installer Emscripten SDK</strong></p>
<pre><code class="language-bash">git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh
</code></pre>
</li>
<li>
<p><strong>Vérifier</strong></p>
<pre><code class="language-bash">emcc --version
jenga diagnose
</code></pre>
</li>
</ol>
<hr>
<h2>🔍 Vérification de l'Installation</h2>
<h3>Test Complet</h3>
<pre><code class="language-bash"># Diagnostic du système
jenga diagnose

# Créer un projet test
mkdir test_jenga &amp;&amp; cd test_jenga

# Créer un fichier .jenga
cat &gt; test.jenga &lt;&lt; 'EOF'
with workspace("Test"):
    with project("Hello"):
        consoleapp()
        files(["main.cpp"])
EOF

# Créer main.cpp
cat &gt; main.cpp &lt;&lt; 'EOF'
#include &lt;iostream&gt;
int main() {
    std::cout &lt;&lt; "Jenga fonctionne !" &lt;&lt; std::endl;
    return 0;
}
EOF

# Build
jenga build

# Run
jenga run --project Hello
</code></pre>
<p><strong>Sortie attendue</strong> :</p>
<pre><code>Jenga fonctionne !
</code></pre>
<hr>
<h2>🐛 Problèmes Courants</h2>
<h3>"jenga: command not found"</h3>
<p><strong>Solution</strong> : Ajouter le répertoire d'installation au PATH.</p>
<pre><code class="language-bash"># Trouver où pip installe les scripts
pip show jenga-build-system

# Ajouter au PATH
export PATH="$HOME/.local/bin:$PATH"
</code></pre>
<h3>"No module named 'Jenga'"</h3>
<p><strong>Solution</strong> : Réinstaller avec pip.</p>
<pre><code class="language-bash">pip uninstall jenga-build-system
pip install jenga-build-system
</code></pre>
<h3>Erreurs de permission (Linux/macOS)</h3>
<p><strong>Solution</strong> : Installer pour l'utilisateur courant.</p>
<pre><code class="language-bash">pip install --user jenga-build-system
</code></pre>
<h3>Python non trouvé (Windows)</h3>
<p><strong>Solution</strong> : Installer Python depuis <a href="https://www.python.org/">python.org</a> et cocher "Add Python to PATH".</p>
<hr>
<h2>📝 Configuration Avancée</h2>
<h3>Fichier de Configuration Global</h3>
<p>Créer <code>~/.jenga/config.json</code> :</p>
<pre><code class="language-json">{
    "default_compiler": "clang++",
    "cache_enabled": true,
    "parallel_jobs": 8,
    "android_ndk": "/path/to/ndk",
    "emscripten": "/path/to/emsdk"
}
</code></pre>
<h3>Variables d'Environnement</h3>

Variable | Description | Exemple
-- | -- | --
JENGA_HOME | Répertoire d'installation | /usr/local/jenga
JENGA_CACHE_DIR | Répertoire de cache | ~/.jenga_cache
ANDROID_NDK_HOME | Android NDK path | /opt/android-ndk
EMSDK | Emscripten SDK path | /opt/emsdk


<hr>
<h2>✅ Prochaines Étapes</h2>
<p>Installation terminée ? Consultez :</p>
<ul>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Quickstart">🚀 Guide de Démarrage Rapide</a></li>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/First-Project">📖 Créer Votre Premier Projet</a></li>
<li><a href="https://github.com/RihenUniverse/Jenga/wiki/Tutorial-Part-1">📚 Tutoriel Partie 1</a></li>
</ul>
<hr>
<p><strong>Besoin d'aide ?</strong> → <a href="https://github.com/RihenUniverse/Jenga/wiki/Troubleshooting">Troubleshooting</a> | <a href="https://github.com/RihenUniverse/Jenga/wiki/FAQ">FAQ</a></p></body></html><!--EndFragment-->
</body>
</html># 💾 Installation de Jenga Build System

Ce guide couvre toutes les méthodes d'installation de Jenga.

---

## 📋 Prérequis

### Systèmes d'Exploitation Supportés
- ✅ Windows 10/11
- ✅ Linux (Ubuntu 20.04+, Debian, Fedora, Arch)
- ✅ macOS 10.15+

### Dépendances Requises
- **Python** 3.7 ou supérieur
- **pip** (gestionnaire de paquets Python)
- **Compilateur C++** (au moins un) :
  - Windows : MSVC (Visual Studio), MinGW, ou Clang
  - Linux : GCC, Clang
  - macOS : Clang (Xcode Command Line Tools)

### Dépendances Optionnelles
- **Android NDK** (pour Android)
- **Xcode** (pour iOS, macOS uniquement)
- **Emscripten** (pour WebAssembly)
- **Git** (recommandé)

---

## 🚀 Méthode 1 : Installation via pip (Recommandé)

### Installation Globale

```bash
pip install jenga-build-system
```

### Installation pour l'utilisateur courant

```bash
pip install --user jenga-build-system
```

### Vérification

```bash
jenga --version
```

**Sortie attendue** :
```
Jenga Build System v1.0.2
```

---

## 📦 Méthode 2 : Installation depuis le code source

### 1. Cloner le repository

```bash
git clone https://github.com/votre-repo/jenga.git
cd jenga
```

### 2. Installer en mode développement

```bash
pip install -e .
```

**Avantage** : Les modifications du code sont immédiatement effectives.

### 3. Ou installer normalement

```bash
pip install .
```

### 4. Vérifier l'installation

```bash
jenga --version
```

---

## 💿 Méthode 3 : Installation depuis le wheel (.whl)

### 1. Télécharger le wheel

Téléchargez `jenga_build_system-1.0.2-py3-none-any.whl` depuis la [[page des releases](https://github.com/votre-repo/jenga/releases)](https://github.com/votre-repo/jenga/releases).

### 2. Installer

```bash
pip install jenga_build_system-1.0.2-py3-none-any.whl
```

---

## 📂 Méthode 4 : Installation portable (sans pip)

### 1. Télécharger l'archive source

Téléchargez `JengaSource.zip` et extrayez-le.

### 2. Ajouter au PATH

#### Windows (PowerShell)
```powershell
$env:PATH += ";C:\path\to\jenga"
```

#### Linux/macOS (Bash)
```bash
export PATH="/path/to/jenga:$PATH"
```

### 3. Utiliser les scripts wrapper

```bash
# Windows
jenga.bat build

# Linux/macOS
./jenga.sh build
```

---

## 🔧 Configuration Post-Installation

### 1. Vérifier les compilateurs

```bash
jenga diagnose
```

**Sortie** :
```
============================================================
  Compilers
============================================================
✓ GCC C++ Compiler (Linux/MinGW)
  Path: /usr/bin/g++
✓ Clang C++ Compiler
  Path: /usr/bin/clang++
✓ MSVC C++ Compiler (Windows)
  Path: C:\Program Files\...\cl.exe
```

### 2. Configurer les variables d'environnement (optionnel)

#### JENGA_HOME
```bash
# Linux/macOS
export JENGA_HOME="/usr/local/jenga"

# Windows
setx JENGA_HOME "C:\Program Files\Jenga"
```

#### JENGA_CACHE_DIR
```bash
# Changer le répertoire de cache
export JENGA_CACHE_DIR="$HOME/.jenga_cache"
```

---

## 🪟 Installation sur Windows

### Option 1 : MSVC (Visual Studio)

1. **Installer Visual Studio 2019/2022**
   - Télécharger depuis [[visualstudio.microsoft.com](https://visualstudio.microsoft.com/)](https://visualstudio.microsoft.com/)
   - Sélectionner "Desktop development with C++"

2. **Installer Jenga**
   ```powershell
   pip install jenga-build-system
   ```

3. **Utiliser Developer Command Prompt**
   - Ouvrir "Developer Command Prompt for VS"
   - Ou appeler `vcvarsall.bat` :
     ```powershell
     "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" x64
     ```

4. **Tester**
   ```powershell
   jenga --version
   ```

### Option 2 : MinGW-w64

1. **Installer MinGW via [MSYS2](https://www.msys2.org/)**
   - Télécharger [MSYS2](https://www.msys2.org/)
   - Installer GCC :
     ```bash
     pacman -S mingw-w64-ucrt-x86_64-gcc
     ```

2. **Ajouter au PATH**
   ```powershell
   $env:PATH += ";C:\msys64\ucrt64\bin"
   ```

3. **Installer Jenga**
   ```powershell
   pip install jenga-build-system
   ```

### Option 3 : Clang sur Windows

1. **Installer LLVM**
   - Télécharger depuis [[llvm.org](https://llvm.org/)](https://llvm.org/)
   - Ou via chocolatey : `choco install llvm`

2. **Installer Jenga**
   ```powershell
   pip install jenga-build-system
   ```

---

## 🐧 Installation sur Linux

### Ubuntu/Debian

```bash
# Installer les dépendances
sudo apt update
sudo apt install build-essential python3 python3-pip

# Installer Jenga
pip3 install jenga-build-system

# Vérifier
jenga --version
```

### Fedora/RHEL

```bash
# Installer les dépendances
sudo dnf install gcc-c++ python3 python3-pip

# Installer Jenga
pip3 install jenga-build-system
```

### Arch Linux

```bash
# Installer les dépendances
sudo pacman -S base-devel python python-pip

# Installer Jenga
pip install jenga-build-system
```

---

## 🍎 Installation sur macOS

### Via Homebrew (Recommandé)

```bash
# Installer les outils de développement
xcode-select --install

# Installer Python
brew install python3

# Installer Jenga
pip3 install jenga-build-system

# Vérifier
jenga --version
```

### Sans Homebrew

```bash
# Installer Xcode Command Line Tools
xcode-select --install

# Installer Jenga
pip3 install jenga-build-system
```

---

## 🤖 Installation des Outils de Cross-Compilation

### Android NDK

1. **Télécharger Android NDK**
   - Via [[Android Studio](https://developer.android.com/studio)](https://developer.android.com/studio)
   - Ou téléchargement direct : [[NDK Downloads](https://developer.android.com/ndk/downloads)](https://developer.android.com/ndk/downloads)

2. **Configurer ANDROID_NDK_HOME**
   ```bash
   export ANDROID_NDK_HOME="/path/to/ndk"
   ```

3. **Vérifier**
   ```bash
   jenga diagnose
   ```

### Emscripten (WebAssembly)

1. **Installer Emscripten SDK**
   ```bash
   git clone https://github.com/emscripten-core/emsdk.git
   cd emsdk
   ./emsdk install latest
   ./emsdk activate latest
   source ./emsdk_env.sh
   ```

2. **Vérifier**
   ```bash
   emcc --version
   jenga diagnose
   ```

---

## 🔍 Vérification de l'Installation

### Test Complet

```bash
# Diagnostic du système
jenga diagnose

# Créer un projet test
mkdir test_jenga && cd test_jenga

# Créer un fichier .jenga
cat > test.jenga << 'EOF'
with workspace("Test"):
    with project("Hello"):
        consoleapp()
        files(["main.cpp"])
EOF

# Créer main.cpp
cat > main.cpp << 'EOF'
#include <iostream>
int main() {
    std::cout << "Jenga fonctionne !" << std::endl;
    return 0;
}
EOF

# Build
jenga build

# Run
jenga run --project Hello
```

**Sortie attendue** :
```
Jenga fonctionne !
```

---

## 🐛 Problèmes Courants

### "jenga: command not found"

**Solution** : Ajouter le répertoire d'installation au PATH.

```bash
# Trouver où pip installe les scripts
pip show jenga-build-system

# Ajouter au PATH
export PATH="$HOME/.local/bin:$PATH"
```

### "No module named 'Jenga'"

**Solution** : Réinstaller avec pip.

```bash
pip uninstall jenga-build-system
pip install jenga-build-system
```

### Erreurs de permission (Linux/macOS)

**Solution** : Installer pour l'utilisateur courant.

```bash
pip install --user jenga-build-system
```

### Python non trouvé (Windows)

**Solution** : Installer Python depuis [[python.org](https://www.python.org/)](https://www.python.org/) et cocher "Add Python to PATH".

---

## 📝 Configuration Avancée

### Fichier de Configuration Global

Créer `~/.jenga/config.json` :

```json
{
    "default_compiler": "clang++",
    "cache_enabled": true,
    "parallel_jobs": 8,
    "android_ndk": "/path/to/ndk",
    "emscripten": "/path/to/emsdk"
}
```

### Variables d'Environnement

| Variable | Description | Exemple |
|----------|-------------|---------|
| `JENGA_HOME` | Répertoire d'installation | `/usr/local/jenga` |
| `JENGA_CACHE_DIR` | Répertoire de cache | `~/.jenga_cache` |
| `ANDROID_NDK_HOME` | Android NDK path | `/opt/android-ndk` |
| `EMSDK` | Emscripten SDK path | `/opt/emsdk` |

---

## ✅ Prochaines Étapes

Installation terminée ? Consultez :

- [[🚀 Guide de Démarrage Rapide](https://github.com/RihenUniverse/Jenga/wiki/Quickstart)](Quickstart)
- [[📖 Créer Votre Premier Projet](https://github.com/RihenUniverse/Jenga/wiki/First-Project)](First-Project)
- [[📚 Tutoriel Partie 1](https://github.com/RihenUniverse/Jenga/wiki/Tutorial-Part-1)](Tutorial-Part-1)

---

**Besoin d'aide ?** → [[Troubleshooting](https://github.com/RihenUniverse/Jenga/wiki/Troubleshooting)](Troubleshooting) | [[FAQ](https://github.com/RihenUniverse/Jenga/wiki/FAQ)](FAQ)