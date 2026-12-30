---
title: "System::Is-Methode"
linktitle: "Is"
second_title: "Aspose.Font für C++"
description: "System::Is-Methode. Top‑Level‑Abgleichsfunktion. Wendet ein Muster auf einen Wert in C++ an."
type: docs
weight: 23700
url: /de/cpp/system/is/
---
## System::Is(const E\&, const A\&) method


Top‑Level‑Abgleichsfunktion. Wendet ein Muster auf einen Wert an.

```cpp
template<typename A,typename E> std::enable_if_t<std::is_base_of<Details::Pattern, A>::value, bool> System::Is(const E &e, const A &a)
```


| Parameter | Beschreibung |
| --- | --- |
| A | Muster‑Typ (muss von Details::Pattern erben). |
| E | Typ des zu vergleichenden Werts. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| e | const E\& | Wert, gegen den verglichen wird. |
| a | const A\& | Muster, das angewendet werden soll. |

### ReturnValue

true, wenn das Muster auf den Wert zutrifft.

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Is(const ExpressionT\&, const ConstantT\&) method


Implementiert die Übersetzung des konstanten 'is'-Musters.

```cpp
template<class ExpressionT,class ConstantT> std::enable_if_t<!std::is_base_of<Details::Pattern, ConstantT>::value, bool> System::Is(const ExpressionT &left, const ConstantT &constant)
```


| Parameter | Beschreibung |
| --- | --- |
| ExpressionT | Typ des linken Ausdrucks. |
| ConstantT | Typ des konstanten Ausdrucks. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| links | const ExpressionT\& | Ausdruck, der geprüft wird. |
| Konstante | const ConstantT\& | Ausdruck, der mit dem linken verglichen wird. |

### ReturnValue

wahr, wenn die Typprüfung erfolgreich ist, sonst falsch.

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Is(const ExpressionT\&, ResultT\&) method


Implementiert die Übersetzung des Deklarations-'is'-Musters.

```cpp
template<class PatternT,class ExpressionT,class ResultT> bool System::Is(const ExpressionT &left, ResultT &result)
```


| Parameter | Beschreibung |
| --- | --- |
| PatternT | Typ, der geprüft werden soll. |
| ExpressionT | Typ des linken Ausdrucks. |
| ResultT | Typ des Ergebnisausdrucks. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| links | const ExpressionT\& | Ausdruck, der geprüft wird. |
| Ergebnis | ResultT\& | Variable, die dem geprüften Typ zugewiesen wird. |

### ReturnValue

wahr, wenn die Typprüfung erfolgreich ist, sonst falsch.

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
