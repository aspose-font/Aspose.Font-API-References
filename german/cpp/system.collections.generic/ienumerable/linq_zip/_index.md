---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip Methode"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font für C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip Methode. Wendet eine angegebene Funktion auf die entsprechenden Elemente zweier Sequenzen an und erzeugt eine Sequenz der Ergebnisse in C++."
type: docs
weight: 3900
url: /de/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


Wendet eine angegebene Funktion auf die entsprechenden Elemente zweier Sequenzen an und erzeugt eine Sequenz der Ergebnisse.

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| Parameter | Beschreibung |
| --- | --- |
| TSecond | Der Typ der Elemente der zweiten Eingabesequenz. |
| TResult | Der Typ der Elemente der Ergebnissequenz. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Sekunde | SharedPtr\<IEnumerable\<TSecond\>\> | Die zweite Sequenz zum Zusammenführen. |
| resultSelector | const Func\<T, TSecond, TResult\>\& | Eine Funktion, die angibt, wie die Elemente aus den beiden Sequenzen zusammengeführt werden. |

### ReturnValue

Ein [System::Collections::Generic::IEnumerable](../), das zusammengeführte Elemente zweier Eingabesequenzen enthält.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<TFirst, TSecond, TResult\>\&) method




```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<TFirst, TSecond, TResult> &resultSelector)
```

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
