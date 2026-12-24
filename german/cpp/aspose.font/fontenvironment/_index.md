---
title: "Aspose::Font::FontEnvironment Klasse"
linktitle: "FontEnvironment"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::FontEnvironment Klasse. Gibt Informationen über die aktuelle Umgebung und Plattform in C++."
type: docs
weight: 600
url: /de/cpp/aspose.font/fontenvironment/
---
## FontEnvironment class


Stellt Informationen über die aktuelle Umgebung und Plattform bereit.

```cpp
class FontEnvironment : public System::Object
```

## Enums

| Aufzählung | Beschreibung |
| --- | --- |
| [ParsingStrictness](./parsingstrictness/) | Parsing‑Striktheitsarten. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [get_CffCommonFontsSettings](./get_cffcommonfontssettings/)() | Einstellungen, die für CFF-Schriften üblich sind. |
| static [get_Current](./get_current/)() | Liefert die aktuelle Umgebung. |
| [get_CurrentPlatformId](./get_currentplatformid/)() | Liefert die aktuelle Plattform‑ID. |
| [get_FontSpecificEncodings](./get_fontspecificencodings/)() const | Speichert spezifische Codierungen für verbraucherorientierte Schriften. Zum Beispiel verwenden PDF-Dokumente Adobe Symbol- und ZapfDingbats-spezifische Codierungen. |
| [get_Strictness](./get_strictness/)() const | Einige Schriften können unerwartete Daten, nicht spezifizierte Funktionen enthalten oder grob beschnitten sein. |
| [set_Strictness](./set_strictness/)(FontEnvironment::ParsingStrictness) | Einige Schriften können unerwartete Daten, nicht spezifizierte Funktionen enthalten oder grob beschnitten sein. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
