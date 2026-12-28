---
title: "System::Is-metod"
linktitle: "Is"
second_title: "Aspose.Font för C++"
description: "System::Is-metod. Top-nivå matchningsfunktion. Tillämpar ett mönster på ett värde i C++."
type: docs
weight: 23700
url: /sv/cpp/system/is/
---
## System::Is(const E\&, const A\&) method


Top-nivå matchningsfunktion. Tillämpar ett mönster på ett värde.

```cpp
template<typename A,typename E> std::enable_if_t<std::is_base_of<Details::Pattern, A>::value, bool> System::Is(const E &e, const A &a)
```


| Parameter | Beskrivning |
| --- | --- |
| A | Mönstertyp (måste ärva från Details::Pattern). |
| E | Typ av värdet att matcha. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| e | const E\& | Värde att matcha mot. |
| a | const A\& | Mönster att tillämpa. |

### ReturnValue

Sant om mönstret matchar värdet.

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Is(const ExpressionT\&, const ConstantT\&) method


Implementerar 'is' konstantmönsteröversättning.

```cpp
template<class ExpressionT,class ConstantT> std::enable_if_t<!std::is_base_of<Details::Pattern, ConstantT>::value, bool> System::Is(const ExpressionT &left, const ConstantT &constant)
```


| Parameter | Beskrivning |
| --- | --- |
| ExpressionT | vänster uttryckstyp. |
| ConstantT | typ av konstantuttryck. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| vänster | const ExpressionT\& | uttryck som kommer att kontrolleras. |
| konstant | const ConstantT\& | uttryck som kommer att jämföras med den vänstra. |

### ReturnValue

sant om typkontrollen lyckas, falskt annars.

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Is(const ExpressionT\&, ResultT\&) method


Implementerar 'is' deklarationsmönsteröversättning.

```cpp
template<class PatternT,class ExpressionT,class ResultT> bool System::Is(const ExpressionT &left, ResultT &result)
```


| Parameter | Beskrivning |
| --- | --- |
| PatternT | typ att kontrollera. |
| ExpressionT | vänster uttryckstyp. |
| ResultT | typ av resultatuttryck. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| vänster | const ExpressionT\& | uttryck som kommer att kontrolleras. |
| resultat | ResultT\& | System::Int32 class |

### ReturnValue

sant om typkontrollen lyckas, falskt annars.

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
