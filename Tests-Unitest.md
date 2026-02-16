## Tests-Unitest

# Tests unitaires avec Unitest

Jenga intègre un framework de tests unitaires léger appelé **Unitest**, écrit en C++.

## Configuration

Dans votre fichier `.jenga`, activez Unitest :

```python
with unitest() as u:
    u.Compile(cxxflags=["-fexceptions"])
```

Vous pouvez aussi utiliser la version précompilée :

```python
with unitest() as u:
    u.Precompiled()
```

## Créer un projet de test

```python
with project("MaLib"):
    staticlib()
    files(["src/**.cpp"])
    includedirs(["include"])

    with test():
        testfiles(["tests/**.cpp"])
```

Les fichiers de tests doivent inclure les en-têtes Unitest :

```cpp
#include <Unitest/Unitest.h>
#include <Unitest/TestMacro.h>
#include "ma_lib.h"

TEST_CASE(Calcul, Addition) {
    ASSERT_EQUAL(5, add(2, 3));
}

TEST_CASE(Calcul, Soustraction) {
    ASSERT_EQUAL(1, sub(3, 2));
}
```

## Lancer les tests

```bash
jenga test
# ou pour un projet spécifique
jenga test --project MaLib
```

## Assertions disponibles

- `ASSERT_TRUE(condition)`
- `ASSERT_FALSE(condition)`
- `ASSERT_EQUAL(expected, actual)`
- `ASSERT_NOT_EQUAL(a, b)`
- `ASSERT_LESS(a, b)`, `ASSERT_LESS_EQUAL(a, b)`
- `ASSERT_GREATER(a, b)`, `ASSERT_GREATER_EQUAL(a, b)`
- `ASSERT_NULL(ptr)`, `ASSERT_NOT_NULL(ptr)`
- `ASSERT_THROWS(expr, exception)`, `ASSERT_NO_THROW(expr)`

## Options de test

Vous pouvez passer des options au programme de test :

```python
with test():
    testoptions(["--verbose", "--color"])
    testmainfile("tests/custom_main.cpp")  # fichier main personnalisé
```

## Exemple complet

Voir l'exemple `04_unit_tests` dans le répertoire `Exemples/`.
