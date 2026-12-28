---
title: "Aspose::Font::CffDataProviders::NameIndexDataProvider-klassen"
linktitle: "NameIndexDataProvider"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::CffDataProviders::NameIndexDataProvider-klassen. Deklarerar funktionalitet för att komma åt CFF Name INDEX-strukturen i C++."
type: docs
weight: 500
url: /sv/cpp/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class


Deklarerar funktionalitet för att komma åt CFF Name INDEX‑struktur.

```cpp
class NameIndexDataProvider : public Aspose::Font::CffDataProviders::ICffIndexDataProvider
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [AddName](./addname/)(const System::String\&) | Lägger till ett teckensnittsnamn i Name INDEX-strukturen. Använd denna metod med försiktighet eftersom varje teckensnittsnamn i CFF Name INDEX-strukturen måste ha en motsvarande DICT-struktur i Top DICT-indexet enligt CFF-specifikationen. |
| virtual [get_Count](./get_count/)() | Antalet objekt i CFF INDEX-strukturen. |
| virtual [GetName](./getname/)(int32_t) | Hämtar namn på teckensnittet på det angivna indexet. |
| virtual [GetRawBytes](./getrawbytes/)() | Hämtar alla byte i CFF INDEX-strukturen. |
| virtual [idx_get](./idx_get/)(int32_t) | Hämtar/ändrar teckensnittets namn på det angivna indexet. |
| virtual [idx_set](./idx_set/)(int32_t, System::String) | Hämtar/ändrar teckensnittets namn på det angivna indexet. |
| virtual [RemoveName](./removename/)(int32_t) | Tar bort namnet på det angivna indexet. Använd den här metoden med försiktighet eftersom varje teckensnittsnamn i CFF Name INDEX-strukturen måste ha en motsvarande DICT-struktur i Top DICT-indexet enligt CFF-specifikationen. |
| virtual [SetName](./setname/)(const System::String\&, int32_t) | Sätter teckensnittets namn på det angivna indexet. |
## Se även

* Class [ICffIndexDataProvider](../icffindexdataprovider/)
* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
