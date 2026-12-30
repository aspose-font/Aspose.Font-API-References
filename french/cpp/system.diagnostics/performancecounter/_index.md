---
title: "System::Diagnostics::PerformanceCounter classe"
linktitle: "PerformanceCounter"
second_title: "Aspose.Font pour C++"
description: "System::Diagnostics::PerformanceCounter classe. Classe factice pour permettre la compilation du code traduit utilisant PerformanceCounter. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour le transmettre aux fonctions en tant qu'argument en C++."
type: docs
weight: 200
url: /fr/cpp/system.diagnostics/performancecounter/
---
## PerformanceCounter class


Classe factice pour permettre la compilation du code traduit utilisant PerformanceCounter. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans le pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour le transmettre aux fonctions en tant qu'argument.

```cpp
class PerformanceCounter : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Close](./close/)() | Arrête toutes les opérations de comptage de performance. |
| [NextValue](./nextvalue/)() | Obtient la prochaine valeur mesurée. |
| [PerformanceCounter](./performancecounter/)() | Crée un compteur de performance. |
| [PerformanceCounter](./performancecounter/)(const String\&, const String\&) | Crée un compteur de performance d'une catégorie spécifique. |
| [PerformanceCounter](./performancecounter/)(const String\&, const String\&, const String\&, const String\&) | Crée un compteur de performance pour une catégorie et un nom d'instance spécifiques. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
