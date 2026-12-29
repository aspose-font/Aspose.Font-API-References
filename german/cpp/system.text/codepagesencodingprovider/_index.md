---
title: "System::Text::CodePagesEncodingProvider‑Klasse"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font für C++"
description: "System::Text::CodePagesEncodingProvider‑Klasse. Stellt einen Codierungsanbieter dar, der Codierungen für bestimmte Codepages in C++ bereitstellt."
type: docs
weight: 200
url: /de/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


Stellt einen Kodierungsanbieter dar, der Kodierungen für bestimmte Codepages bereitstellt.

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [get_Instance](./get_instance/)() | Liefert die Singleton‑Instanz des [CodePagesEncodingProvider](./). |
| [GetEncoding](./getencoding/)(const String\&) override | Ermittelt die Codierung, die dem angegebenen Namen zugeordnet ist. |
| [GetEncoding](./getencoding/)(int) override | Ermittelt die Codierung, die der angegebenen Code‑Seiten‑Kennung zugeordnet ist. |
## Hinweise


Diese Klasse wird typischerweise verwendet, um Codierungen für [Windows](../../system.windows/) Codepages (z. B. Windows-1252, ISO-8859-1) zu registrieren und abzurufen, die standardmäßig in der regulären [Encoding](../encoding/) Klasse nicht unterstützt werden und sonst nur im Desktop‑.NET‑Framework verfügbar sind.
## Siehe auch

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
