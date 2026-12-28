---
title: "System::Collections::Generic::IEnumerable::LINQ_FirstOrDefault method"
linktitle: "LINQ_FirstOrDefault"
second_title: "Aspose.Font för C++"
description: "System::Collections::Generic::IEnumerable::LINQ_FirstOrDefault method. Returnerar det första elementet i en sekvens, eller ett standardvärde om sekvensen är tom i C++."
type: docs
weight: 1800
url: /sv/cpp/system.collections.generic/ienumerable/linq_firstordefault/
---
## IEnumerable::LINQ_FirstOrDefault() method


Returnerar det första elementet i en sekvens, eller ett standardvärde om sekvensen är tom.

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_FirstOrDefault()
```


### ReturnValue

Det första elementet i sekvensen eller ett standardkonstrukt värde om sekvensen är tom.

## Se även

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_FirstOrDefault(std::function\<bool(T)>) method


Returnerar det första elementet i sekvensen som uppfyller ett villkor eller ett standardvärde om ett sådant element inte finns.

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_FirstOrDefault(std::function<bool(T)> predicate)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| predicate | std::function\<bool(T)> | En funktion för att testa varje element mot ett villkor. |

### ReturnValue

default(T) om källan är tom eller om inget element klarar testet som anges av predikatet; annars det första elementet i källan som klarar testet som anges av predikatet.

## Se även

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
