---
title: "System::Runtime::InteropServices::MemoryMarshal Klasse"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font für C++"
description: "System::Runtime::InteropServices::MemoryMarshal Klasse. Stellt eine Implementierung für Speicher-Marshalling bereit. Nur zur Kompatibilität mit übersetztem Code, da auf der C++-Seite kein verwalteter Code unterstützt wird. Dies ist ein statischer Typ ohne Instanzdienste. Sie sollten unter keinen Umständen Instanzen davon in C++ erzeugen."
type: docs
weight: 200
url: /de/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


Bietet eine Speicher‑Marshalling‑Implementierung. Nur zur Kompatibilität mit übersetztem Code, da auf der C++‑Seite kein verwalteter Code unterstützt wird. Es handelt sich um einen statischen Typ ohne Instanzdienste. Sie sollten niemals Instanzen davon auf irgendeine Weise erstellen.

```cpp
class MemoryMarshal
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | Wandelt ein [Span](../../system/span/) eines primitiven Typs T in ein [Span](../../system/span/) von Bytes um. |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | Wandelt ein [ReadOnlyMemory](../../system/readonlymemory/) in ein veränderbares [Memory](../../system/memory/) um. |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | Wandelt ein [Span](../../system/span/) eines primitiven Typs TFrom in einen anderen primitiven Typ TTo um. |
| static [GetReference](./getreference/)(const Span\<T\>\&) | Gibt eine Referenz auf das erste Element des angegebenen Span zurück. |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | Gibt eine Referenz auf das erste Element des angegebenen schreibgeschützten Span zurück. |
## Siehe auch

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
