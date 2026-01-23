# 🎯 Filters et Configurations

Maîtriser les filters pour des builds conditionnels.

## 📖 Configurations

### Définir des Configurations
```python
configurations(["Debug", "Release", "Shipping"])
```

### Utiliser les Filters
```python
with filter("configurations:Debug"):
    defines(["DEBUG"])
    optimize("Off")
    symbols("On")
```

## 🌍 Filters par Plateforme
```python
with filter("system:Windows"):
    links(["user32"])

with filter("system:Linux"):
    links(["pthread"])
```

## 🔗 Filters Combinés
```python
with filter("configurations:Debug and system:Windows"):
    defines(["DEBUG_WIN"])
```
