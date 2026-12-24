---
title: "System::ObjectExt::CoalesceVoid méthode"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font pour C++"
description: "System::ObjectExt::CoalesceVoid méthode. Implémentation de l'opérateur ''??'' dans le cas où la partie droite renvoie void (elle lance une exception, par exemple) en C++."
type: docs
weight: 800
url: /fr/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


Implémentation de l'opérateur '??' dans le cas où la partie droite renvoie void (elle lève une exception, par exemple).

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


| Paramètre | Description |
| --- | --- |
| T0 | Type de valeur LHS. |
| T1 | Type du lambda encapsulant l'expression RHS. |

| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | T0 | Valeur LHS. |
| func | T1 | Expression RHS. |

### ReturnValue

Exécute func lorsque la valeur est nullptr et renvoie la valeur.

## Voir aussi

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
