# 🌐 Build WebAssembly (Emscripten)

Compiler pour le Web avec Emscripten.

## 🔧 Setup

### Installer Emscripten
```bash
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh
```

### Configuration
```python
with toolchain("emscripten", "em++"):
    cppcompiler("em++")
```

## 🔨 Build
```bash
jenga build --platform Emscripten
```

## 📦 Output
Génère : `app.html`, `app.js`, `app.wasm`

## 📚 Voir Aussi
- [Cross-Platform Guide](https://docs.jenga.build/cross)
