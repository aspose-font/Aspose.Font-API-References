---
title: "Klasse FontDefinition"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Sources.FontDefinition-Klasse. Stellt die Definition eines Font-Dateisatzes dar. Diese Klasse enthält Felder, die nicht mit internen Font-Daten zusammenhängen. Diese Felder beschreiben die Font-Platzierung und weitere Daten, die zum Laden einer Font aus einer Font-Quelldatei, Speicher usw. benötigt werden."
type: docs
weight: 770
url: /de/net/aspose.font.sources/fontdefinition/
---
## FontDefinition class

Stellt die Definition eines Font-Dateisatzes dar. Diese Klasse enthält Felder, die nicht mit internen Font-Daten zusammenhängen. Diese Felder beschreiben die Font-Platzierung und weitere Daten, die zum Laden des Fonts aus einer Font-Quelle (Datei, Speicher usw.) benötigt werden.

```csharp
public class FontDefinition
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [FontDefinition](fontdefinition/#constructor)(FontType, FontFileDefinition) | Erstellt eine eindateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_1)(FontType, FontFileDefinition[]) | Erstellt eine mehrdateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_2)(FontType, StreamSource) | Erstellt eine eindateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_3)(FontType, string, StreamSource) | Erstellt eine eindateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_6)(string, FontType, FontFileDefinition) | Erstellt eine eindateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_4)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition) | Erstellt eine mehrdateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_5)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition[]) | Erstellt eine mehrdateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_7)(string, FontType, string, StreamSource) | Erstellt eine eindateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_8)(string, string, FontType, FontFileDefinition) | Erstellt eine eindateige Font-Definition. |
| [FontDefinition](fontdefinition/#constructor_9)(string, string, FontType, FontFileDefinition[]) | Erstellt eine mehrdateige Font-Definition. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [FileDefinitions](../../aspose.font.sources/fontdefinition/filedefinitions/) { get; } | Liefert die Sammlung von Dateidefinitionen. |
| virtual [FontName](../../aspose.font.sources/fontdefinition/fontname/) { get; } | Gibt den Font-Namen zurück. |
| virtual [FontNames](../../aspose.font.sources/fontdefinition/fontnames/) { get; } | Liefert die Font-Namen als ein [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |
| [FontType](../../aspose.font.sources/fontdefinition/fonttype/) { get; } | Liefert den Font-Typ. |
| virtual [PostscriptName](../../aspose.font.sources/fontdefinition/postscriptname/) { get; } | Liefert den Postscript-Font-Namen. |
| [PostscriptNames](../../aspose.font.sources/fontdefinition/postscriptnames/) { get; } | Liefert die Postscript-Font-Namen als ein [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open)(StreamSource, FontType) | Gibt die FontDefinition für die Font-Stream-Quelle und den Font-Typ zurück. |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open_1)(string, FontType) | Gibt die FontDefinition für die Font-Datei und den Font-Typ zurück. |

### Siehe auch

* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


