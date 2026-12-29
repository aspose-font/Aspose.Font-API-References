---
title: "System::Collections::Generic::IEnumerable::LINQ_Max Methode"
linktitle: "LINQ_Max"
second_title: "Aspose.Font für C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Max Methode. Gibt das maximale Element der Sequenz in C++ zurück."
type: docs
weight: 2200
url: /de/cpp/system.collections.generic/ienumerable/linq_max/
---
## IEnumerable::LINQ_Max() method


Gibt das maximale Element der Sequenz zurück.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Max()
```


### ReturnValue

Der maximale Wert in der Sequenz.

## Siehe auch

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Max(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Max(const Func<Source, ResultType> &selector)
```

## Siehe auch

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Max(const Func\<T, ResultType\>\&) method


Ruft eine Transformationsfunktion für jedes Element einer generischen Sequenz auf und gibt den maximalen resultierenden Wert zurück.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Max(const Func<T, ResultType> &selector)
```


| Parameter | Beschreibung |
| --- | --- |
| ResultType | Der Typ des von dem Selektor zurückgegebenen Werts. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Eine Transformationsfunktion, die auf jedes Element angewendet wird. |

### ReturnValue

Der Höchstwert in der Sequenz.

## Siehe auch

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
