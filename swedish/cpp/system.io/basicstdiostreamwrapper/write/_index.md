---
title: "System::IO::BasicSTDIOStreamWrapper::Write metod"
linktitle: "Skriv"
second_title: "Aspose.Font för C++"
description: "System::IO::BasicSTDIOStreamWrapper::Write metod. Om omslagsläget är binärt, skriver den till strömmen det angivna delintervallet av byte från den angivna bytearrayen, annars konverteras det angivna delintervallet av byte från den angivna bytearrayen till char_type-typ och skrivs sedan resultatet till strömmen i C++."
type: docs
weight: 700
url: /sv/cpp/system.io/basicstdiostreamwrapper/write/
---
## BasicSTDIOStreamWrapper::Write(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) method


Om omslagsläget är binärt, skrivs det angivna delintervallet av byte från den angivna byte‑arrayen till strömmen, annars konverteras det angivna delintervallet av byte från den angivna byte‑arrayen till [char_type](../char_type/)‑typen och sedan skrivs resultatet till strömmen.

```cpp
virtual void System::IO::BasicSTDIOStreamWrapper<T, typename>::Write(const ArrayPtr<uint8_t> &buffer, int32_t offset, int32_t count) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| buffer | const ArrayPtr\<uint8_t\>\& | Arrayen som innehåller byte‑värdena att skriva. |
| offset | int32_t | Ett 0-baserat index för elementet i **buffer** där delområdet att skriva börjar |
| count | int32_t | Antalet element i delintervallet att skriva |

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [BasicSTDIOStreamWrapper](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## BasicSTDIOStreamWrapper::Write(const System::Details::ArrayView\<uint8_t\>\&, int32_t, int32_t) method


Skriver det angivna delintervallet av byte från den angivna bytearrayen till strömmen.

```cpp
virtual void System::IO::BasicSTDIOStreamWrapper<T, typename>::Write(const System::Details::ArrayView<uint8_t> &buffer, int32_t offset, int32_t count) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| buffer | const System::Details::ArrayView\<uint8_t\>\& | Arrayvyn som innehåller byte att skriva |
| offset | int32_t | Ett 0‑baserat index för elementet i **buffer** där delintervallet att skriva börjar |
| count | int32_t | Antalet element i delintervallet att skriva |

## Se även

* Class [BasicSTDIOStreamWrapper](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
