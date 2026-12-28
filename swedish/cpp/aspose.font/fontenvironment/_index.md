---
title: "Aspose::Font::FontEnvironment klass"
linktitle: "FontEnvironment"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::FontEnvironment klass. Tillhandahåller information om den aktuella miljön och plattformen i C++."
type: docs
weight: 600
url: /sv/cpp/aspose.font/fontenvironment/
---
## FontEnvironment class


Tillhandahåller information om den aktuella miljön och plattformen.

```cpp
class FontEnvironment : public System::Object
```

## Enums

| Enum | Beskrivning |
| --- | --- |
| [ParsingStrictness](./parsingstrictness/) | Typer av parseringsstrikthet. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [get_CffCommonFontsSettings](./get_cffcommonfontssettings/)() | Inställningar gemensamma för CFF-teckensnitt. |
| static [get_Current](./get_current/)() | Hämtar aktuell miljö. |
| [get_CurrentPlatformId](./get_currentplatformid/)() | Hämtar aktuellt plattforms-id. |
| [get_FontSpecificEncodings](./get_fontspecificencodings/)() const | Lagrar specifika kodningar för konsumentmedvetna teckensnitt. Till exempel använder PDF-dokument Adobe Symbol- och ZapfDingbats-specifika kodningar. |
| [get_Strictness](./get_strictness/)() const | Vissa teckensnitt kan innehålla oväntade data, ospecificerade funktioner, eller kan vara grovt beskurna. |
| [set_Strictness](./set_strictness/)(FontEnvironment::ParsingStrictness) | Vissa teckensnitt kan innehålla oväntade data, ospecificerade funktioner, eller kan vara grovt beskurna. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
