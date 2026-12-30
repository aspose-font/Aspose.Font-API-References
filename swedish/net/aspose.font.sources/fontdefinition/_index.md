---
title: "Klass FontDefinition"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Sources.FontDefinition-klass. Representerar definition av teckensnittsfilsats. Denna klass innehåller fält som inte är relaterade till teckensnittets interna data. Dessa fält beskriver teckensnittets placering och annan data som behövs för att ladda teckensnittet från någon teckensnittskällfil, minne etc."
type: docs
weight: 770
url: /sv/net/aspose.font.sources/fontdefinition/
---
## FontDefinition class

Representerar definition av Font-filsats. Denna klass innehåller fält som inte är relaterade till Font:s interna data. Dessa fält beskriver Font:s placering och annan data som behövs för att ladda Font från någon Font-källa (fil, minne osv).

```csharp
public class FontDefinition
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [FontDefinition](fontdefinition/#constructor)(FontType, FontFileDefinition) | Skapar en enkelfilsdefinition för teckensnitt. |
| [FontDefinition](fontdefinition/#constructor_1)(FontType, FontFileDefinition[]) | Skapar en teckensnittdefinition med flera filer. |
| [FontDefinition](fontdefinition/#constructor_2)(FontType, StreamSource) | Skapar en enkelfilsdefinition för teckensnitt. |
| [FontDefinition](fontdefinition/#constructor_3)(FontType, string, StreamSource) | Skapar en enkelfilsdefinition för teckensnitt. |
| [FontDefinition](fontdefinition/#constructor_6)(string, FontType, FontFileDefinition) | Skapar en enkelfilsdefinition för teckensnitt. |
| [FontDefinition](fontdefinition/#constructor_4)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition) | Skapar en teckensnittdefinition med flera filer. |
| [FontDefinition](fontdefinition/#constructor_5)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition[]) | Skapar en teckensnittdefinition med flera filer. |
| [FontDefinition](fontdefinition/#constructor_7)(string, FontType, string, StreamSource) | Skapar en enkelfilsdefinition för teckensnitt. |
| [FontDefinition](fontdefinition/#constructor_8)(string, string, FontType, FontFileDefinition) | Skapar en enkelfilsdefinition för teckensnitt. |
| [FontDefinition](fontdefinition/#constructor_9)(string, string, FontType, FontFileDefinition[]) | Skapar en teckensnittdefinition med flera filer. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [FileDefinitions](../../aspose.font.sources/fontdefinition/filedefinitions/) { get; } | Hämtar samling av fildefinitioner. |
| virtual [FontName](../../aspose.font.sources/fontdefinition/fontname/) { get; } | Returnerar teckensnittets namn. |
| virtual [FontNames](../../aspose.font.sources/fontdefinition/fontnames/) { get; } | Hämtar teckensnittsnamn som en [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |
| [FontType](../../aspose.font.sources/fontdefinition/fonttype/) { get; } | Hämtar teckensnittstyp. |
| virtual [PostscriptName](../../aspose.font.sources/fontdefinition/postscriptname/) { get; } | Hämtar PostScript-teckensnittets namn. |
| [PostscriptNames](../../aspose.font.sources/fontdefinition/postscriptnames/) { get; } | Hämtar PostScript-teckensnittsnamn som en [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open)(StreamSource, FontType) | Returnerar FontDefinition för teckensnittsströmkälla och teckensnittstyp. |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open_1)(string, FontType) | Returnerar FontDefinition för teckensnittfil och teckensnittstyp. |

### Se även

* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


