---
title: "Aspose::Font::CffDataProviders::StringIndexDataProvider klass"
linktitle: "StringIndexDataProvider"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::CffDataProviders::StringIndexDataProvider klass. Deklarerar funktionalitet för att komma åt CFF String INDEX-strukturen i C++."
type: docs
weight: 700
url: /sv/cpp/aspose.font.cffdataproviders/stringindexdataprovider/
---
## StringIndexDataProvider class


Deklarerar funktionalitet för att komma åt CFF String INDEX‑struktur.

```cpp
class StringIndexDataProvider : public Aspose::Font::CffDataProviders::ICffIndexDataProvider
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [AddString](./addstring/)(const System::String\&) | Lägger till en sträng i CFF String INDEX-strukturen. |
| virtual [get_Count](./get_count/)() | Antalet objekt i CFF INDEX-strukturen. |
| virtual [GetRawBytes](./getrawbytes/)() | Hämtar alla byte i CFF INDEX-strukturen. |
| virtual [GetString](./getstring/)(int32_t) | Hämtar strängen på det angivna indexet från CFF String INDEX-strukturen. |
| virtual [idx_get](./idx_get/)(int32_t) | Hämtar/ändrar strängen på det angivna indexet. |
| virtual [idx_set](./idx_set/)(int32_t, System::String) | Hämtar/ändrar strängen på det angivna indexet. |
| virtual [RemoveString](./removestring/)(int32_t) | Tar bort strängen från CFF String Index-strukturen på det angivna indexet. |
| virtual [SetString](./setstring/)(const System::String\&, int32_t) | Sätter strängen i CFF String Index-strukturen på det angivna indexet. |
## Se även

* Class [ICffIndexDataProvider](../icffindexdataprovider/)
* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
