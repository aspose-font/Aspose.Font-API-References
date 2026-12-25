---
title: "Aspose::Font::CffDataProviders::StringIndexDataProvider Klasse"
linktitle: "StringIndexDataProvider"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::CffDataProviders::StringIndexDataProvider Klasse. Deklariert Funktionalität zum Zugriff auf die CFF String INDEX Struktur in C++."
type: docs
weight: 700
url: /de/cpp/aspose.font.cffdataproviders/stringindexdataprovider/
---
## StringIndexDataProvider class


Deklariert Funktionalität zum Zugriff auf die CFF-String-INDEX-Struktur.

```cpp
class StringIndexDataProvider : public Aspose::Font::CffDataProviders::ICffIndexDataProvider
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [AddString](./addstring/)(const System::String\&) | Fügt einen String in die CFF String INDEX Struktur ein. |
| virtual [get_Count](./get_count/)() | Die Anzahl der Objekte in der CFF INDEX-Struktur. |
| virtual [GetRawBytes](./getrawbytes/)() | Ermittelt alle Bytes der CFF INDEX-Struktur. |
| virtual [GetString](./getstring/)(int32_t) | Liest den String am angegebenen Index aus der CFF String INDEX Struktur. |
| virtual [idx_get](./idx_get/)(int32_t) | Liest/setzt den String am angegebenen Index. |
| virtual [idx_set](./idx_set/)(int32_t, System::String) | Liest/setzt den String am angegebenen Index. |
| virtual [RemoveString](./removestring/)(int32_t) | Entfernt den String aus der CFF String Index Struktur am angegebenen Index. |
| virtual [SetString](./setstring/)(const System::String\&, int32_t) | Setzt den String in der CFF String Index Struktur am angegebenen Index. |
## Siehe auch

* Class [ICffIndexDataProvider](../icffindexdataprovider/)
* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
