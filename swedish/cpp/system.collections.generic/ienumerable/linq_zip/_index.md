---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip metod"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font för C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip metod. Tillämpar en specificerad funktion på motsvarande element i två sekvenser och producerar en sekvens av resultaten i C++."
type: docs
weight: 3900
url: /sv/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


Applicerar en angiven funktion på motsvarande element i två sekvenser och producerar en sekvens av resultaten.

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| Parameter | Beskrivning |
| --- | --- |
| TSecond | Typen av elementen i den andra inmatningssekvensen. |
| TResult | Typen av elementen i resultatsekvensen. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sekund | SharedPtr\<IEnumerable\<TSecond\>\> | Den andra sekvensen att slå samman. |
| resultSelector | const Func\<T, TSecond, TResult\>\& | En funktion som specificerar hur man slår samman elementen från de två sekvenserna. |

### ReturnValue

En [System::Collections::Generic::IEnumerable](../) som innehåller sammanslagna element från två inmatningssekvenser.

## Se även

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

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
