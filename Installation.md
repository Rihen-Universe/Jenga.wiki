## Installation

# Installation de Jenga

## Prérequis

- **Python** 3.8 ou supérieur
- **Système d'exploitation** : Windows 10+, Linux (Ubuntu 18.04+), macOS 10.15+
- **Compilateurs** : au moins un compilateur C/C++ (MSVC, GCC, Clang, etc.)

## Installation depuis PyPI

```bash
pip install Jenga
```

Vérifiez l'installation :

```bash
jenga --version
```

## Installation depuis les sources

```bash
git clone https://github.com/RihenUniverse/Jenga.git
cd Jenga
pip install -e .
```

## Lancement

- **Windows** : `jenga.bat`
- **Linux/macOS** : `./jenga.sh`

## Dépendances optionnelles

- **watchdog** : pour la commande `watch` (surveillance de fichiers)
- **requests** : pour certaines fonctionnalités réseau

Elles sont installées automatiquement avec la commande pip.
