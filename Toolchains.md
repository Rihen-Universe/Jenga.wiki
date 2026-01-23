# 🔨 Toolchains et Compilateurs

Guide complet des toolchains : GCC, Clang, MSVC, et cross-compilation.

## 🎯 Toolchains Supportés

### GCC
```python
with toolchain("gcc", "g++"):
    cppcompiler("g++")
    ccompiler("gcc")
```

### Clang
```python
with toolchain("clang", "clang++"):
    cppcompiler("clang++")
```

### MSVC
```python
with toolchain("msvc", "cl.exe"):
    cppcompiler("cl.exe")
    linker("link.exe")
    archiver("lib.exe")
```

## 🌍 Cross-Compilation

### Android NDK
```python
with toolchain("android", "aarch64-linux-android-clang++"):
    cppcompiler("aarch64-linux-android21-clang++")
    sysroot("$ANDROID_NDK_HOME/sysroot")
```

## 📚 Voir Aussi
- [Windows Build](Windows-Build)
- [Android Build](Android-Build)
