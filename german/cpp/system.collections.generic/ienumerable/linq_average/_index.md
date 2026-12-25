---
title: "System::Collections::Generic::IEnumerable::LINQ_Average Methode"
linktitle: "LINQ_Average"
second_title: "Aspose.Font für C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Average Methode. Berechnet den Durchschnitt einer Sequenz numerischer Werte in C++."
type: docs
weight: 900
url: /de/cpp/system.collections.generic/ienumerable/linq_average/
---
## IEnumerable::LINQ_Average() method


Berechnet den Durchschnitt einer Sequenz numerischer Werte.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Average()
```


### ReturnValue

Der Durchschnitt der Werte in der Sequenz.

## Siehe auch

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<Source, ResultType> &selector)
```

## Siehe auch

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<T, ResultType\>\&) method


Berechnet den Durchschnitt einer Sequenz von Werten, die durch Aufrufen einer Transformationsfunktion für jedes Element der Eingabesequenz erhalten werden.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<T, ResultType> &selector)
```


| Parameter | Beschreibung |
| --- | --- |
| ResultType | Der Typ des von dem Selektor zurückgegebenen Werts. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Eine Transformationsfunktion, die auf jedes Element angewendet wird. |

### ReturnValue

Der Durchschnitt der projizierten Werte.

## Siehe auch

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
