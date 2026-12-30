---
title: "System::Buffers::ArrayPool-klass"
linktitle: "ArrayPool"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ArrayPool-klass. Tillhandahåller en trådsäker pool för återanvändning av hanterade array-instanser (ArrayPtr<T>) i C++."
type: docs
weight: 200
url: /sv/cpp/system.buffers/arraypool/
---
## ArrayPool class


Tillhandahåller en trådsäker pool för återanvändning av hanterade array-instanser ([ArrayPtr<T>](../../system/arrayptr/)).

```cpp
template<typename T>class ArrayPool : public System::Object
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element som hålls av poolade arrayer. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | Skapar en [ArrayPool](./)-instans. |
| static [Create](./create/)(int32_t, int32_t) | Skapar en ny pool-instans med anpassade konfigurationsalternativ. |
| static [get_Shared](./get_shared/)() | Hämtar den processomfattande delade poolinstansen. Instansen skapas lat vid första åtkomst och konfigureras med standardalternativen. |
| [Rent](./rent/)(int32_t) | Erhåller en buffert som är minst **minimumLength** lång. |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | Returnerar en tidigare uthyrd buffert till poolen. |

## Se även

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
