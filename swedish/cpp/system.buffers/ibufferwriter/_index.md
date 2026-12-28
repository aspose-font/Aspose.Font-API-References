---
title: "System::Buffers::IBufferWriter klass"
linktitle: "IBufferWriter"
second_title: "Aspose.Font för C++"
description: "System::Buffers::IBufferWriter klass. Representerar en mottagare för data, där en konsument kan skriva data. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 400
url: /sv/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


Representerar en mottagare för data, där en konsument kan skriva data. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i [System::SmartPtr](../../system/smartptr/) pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av elementet som hålls av skrivaren. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | Meddelar [IBufferWriter](./)-implementationen att **count** element har skrivits till utdata. |
| virtual [GetMemory](./getmemory/)(int32_t) | Returnerar ett [Memory](../../system/memory/) som kan skrivas till, och som garanterat har minst **sizeHint** element. |
| virtual [GetSpan](./getspan/)(int32_t) | Returnerar ett [Span](../../system/span/) som kan skrivas till, och som garanterat har minst **sizeHint** element. |

## Se även

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
