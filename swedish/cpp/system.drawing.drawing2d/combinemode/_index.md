---
title: "System::Drawing::Drawing2D::CombineMode enum"
linktitle: "CombineMode"
second_title: "Aspose.Font för C++"
description: "System::Drawing::Drawing2D::CombineMode enum. Anger hur klippningsregioner kombineras i C++."
type: docs
weight: 1400
url: /sv/cpp/system.drawing.drawing2d/combinemode/
---
## CombineMode enum


Anger hur beskärningsregioner kombineras.

```cpp
enum class CombineMode
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Replace | 0 | En klippningsregion ersätts av en annan. |
| Intersect | 1 | De två klippningsregionerna kombineras genom att ta deras intersektion. |
| Union | 2 | De två klippningsregionerna kombineras genom att ta unionen av båda. |
| Xor | 3 | De två klippningsregionerna kombineras genom att ta endast området som omsluts av den ena eller den andra regionen, men inte båda. |
| Exclude | 4 | Två klippningsregioner kombineras genom att ta området av den första regionen som inte skär den andra. |
| Complement | 5 | Två beskärningsregioner kombineras genom att ta området av den andra regionen som inte skär över den första. |

## Se även

* Namespace [System::Drawing::Drawing2D](../)
* Library [Aspose.Font for C++](../../)
