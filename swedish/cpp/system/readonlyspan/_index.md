---
title: "System::ReadOnlySpan‑klass"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font för C++"
description: "System::ReadOnlySpan‑klass. Avsedd för användning inom Span‑klassen i C++."
type: docs
weight: 6100
url: /sv/cpp/system/readonlyspan/
---
## ReadOnlySpan class


Avsedd för användning inom klassen [Span](../span/).

```cpp
template<typename T>class ReadOnlySpan : public System::Details::SpanCore<const T, ReadOnlySpan<T>, Span<T>>
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element i spannen. Denna klass tillhandahåller ett typ‑säkert sätt att arbeta med sammanhängande sekvenser av objekt i skrivskyddat läge. Den kan användas för att omsluta arrayer, stack‑arrayer eller råpekare samtidigt som gränskontroll upprätthålls. [ReadOnlySpan](./) äger inte minnet den pekar på – den är bara en vy över befintligt minne. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [ReadOnlySpan](./readonlyspan/)() | Skapar en tom skrivskyddad span. |
| [ReadOnlySpan](./readonlyspan/)(const Span\<T\>\&) | Skapar en skrivskyddad span från en vanlig span. |
| [ReadOnlySpan](./readonlyspan/)(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) | Skapar en skrivskyddad span från en strängliteral. |
| static [to_ReadOnlySpan](./to_readonlyspan/)(const typename BaseType::ArrayPtrT\&) | Konverterar en array till en [ReadOnlySpan](./). |
## Anmärkningar


Representerar ett skrivskyddat sammanhängande område av godtyckligt minne.

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
