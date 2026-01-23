# 🐧 Build Linux

Compiler pour Linux avec GCC ou Clang.

## 🔨 GCC

### Installation
```bash
# Ubuntu/Debian
sudo apt install build-essential

# Fedora
sudo dnf install gcc-c++
```

### Build
```bash
jenga build
```

## 🎨 Clang

### Installation
```bash
sudo apt install clang
```

### Configuration
```python
with toolchain("clang", "clang++"):
    cppcompiler("clang++")
```

## 📦 Bibliothèques Système
```python
links(["pthread", "dl", "m", "rt"])
```

## 📚 Voir Aussi
- [Toolchains](Toolchains)
- [Cross-Platform Guide](https://docs.jenga.build/cross)
