# ✅ Tests Unitaires avec Unitest

Framework de tests intégré dans Jenga.

## 🎯 Créer des Tests
```cpp
#include <Unitest/Unitest.h>

TEST(MathTest) {
    ASSERT_EQUAL(2 + 2, 4);
    ASSERT_TRUE(5 > 3);
}

TEST_CASE(MathTest, Addition) {
    ASSERT_EQUAL(2 + 2, 4);
    ASSERT_TRUE(5 > 3);
}
```

## ⚙️ Configuration
```python
with project("Tests"):
    consoleapp()
    files(["tests/**.cpp"])
    dependson(["Unitest"])  # Framework de test
```

## 🔨 Build & Run
```bash
jenga build --project Tests
jenga run --project Tests
```

## 📊 Macros Disponibles
- `TEST(name)` - Déclarer un test
- `TEST_CASE(Class_name, Function)` - Declarer un test
- `ASSERT_EQUAL(a, b)` - Égalité
- `ASSERT_TRUE(cond)` - Condition vraie
- `ASSERT_FALSE(cond)` - Condition fausse
- `ASSERT_NEAR(a, b, eps)` - Égalité approximative
