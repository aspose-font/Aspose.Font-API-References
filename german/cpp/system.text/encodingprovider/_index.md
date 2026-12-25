---
title: "System::Text::EncodingProvider Klasse"
linktitle: "EncodingProvider"
second_title: "Aspose.Font für C++"
description: "System::Text::EncodingProvider Klasse. Stellt eine Basisklasse für Codierungs‑Provider dar, die Zeichenkodierungsinformationen in C++ bereitstellen."
type: docs
weight: 2100
url: /de/cpp/system.text/encodingprovider/
---
## EncodingProvider class


Stellt eine Basisklasse für Kodierungsanbieter dar, die Zeichenkodierungsinformationen bereitstellen.

```cpp
class EncodingProvider : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [GetEncoding](./getencoding/)(const String\&) | Ermittelt die Codierung, die dem angegebenen Namen zugeordnet ist. |
| virtual [GetEncoding](./getencoding/)(int) | Ermittelt die Codierung, die der angegebenen Code‑Seiten‑Kennung zugeordnet ist. |
## Hinweise


Abgeleitete Klassen überschreiben die GetEncoding‑Methoden, um Unterstützung für bestimmte Zeichenkodierungen bereitzustellen oder das Standardverhalten der System‑Kodierungsauflösung zu überschreiben.
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
