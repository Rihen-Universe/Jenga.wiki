# 🪟 Build Windows

Compiler pour Windows avec MSVC, MinGW, ou Clang.

## 🔨 MSVC (Visual Studio)

### Setup
1. Installer Visual Studio 2019/2022
2. Ouvrir Developer Command Prompt
```powershell
jenga build
```

### Configuration
```python
with toolchain("msvc", "cl.exe"):
    cppcompiler("cl.exe")
    linker("link.exe")
```

## 🔧 MinGW

### Installation
```bash
# MSYS2
pacman -S mingw-w64-ucrt-x86_64-gcc
```

### Build
```bash
jenga build
```

## 🎯 Clang sur Windows
```bash
choco install llvm
jenga build
```

## 📚 Voir Aussi
- [Toolchains](Toolchains)
- [MSVC Guide Complet](https://docs.jenga.build/msvc)
