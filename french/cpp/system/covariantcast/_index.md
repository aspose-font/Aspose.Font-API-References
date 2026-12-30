---
title: "méthode System::CovariantCast"
linktitle: "CovariantCast"
second_title: "Aspose.Font pour C++"
description: "Méthode System::CovariantCast. Effectue un cast covariant d'un objet vers l'interface covariante qu'il implémente en C++."
type: docs
weight: 17700
url: /fr/cpp/system/covariantcast/
---
## System::CovariantCast method


Effectue un cast covariant d'un objet vers l'interface covariante qu'il implémente.

```cpp
template<class From,class To> auto System::CovariantCast(const From &from)
```


| Paramètre | Description |
| --- | --- |
| From | Type de l'interface à convertir. |
| Vers | Type de l'interface cible du cast. |

| Paramètre | Type | Description |
| --- | --- | --- |
| from | const From\& | [Object](../object/) qui implémente l'interface de type From à partir de laquelle effectuer le cast. |

### ReturnValue

Adaptateur proxy qui implémente l'interface To et stocke l'objet source à l'intérieur.

## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
