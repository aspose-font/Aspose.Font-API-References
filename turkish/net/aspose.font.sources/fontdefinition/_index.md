---
title: "Sınıf FontDefinition"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Sources.FontDefinition sınıfı. Font dosyası kümesi tanımını temsil eder. Bu sınıf, fontun iç verileriyle ilgili olmayan alanlar içerir. Bu alanlar font konumunu ve bazı font kaynak dosyası belleğinden font yüklemek için gereken diğer verileri tanımlar vb."
type: docs
weight: 770
url: /tr/net/aspose.font.sources/fontdefinition/
---
## FontDefinition class

Font dosya seti tanımını temsil eder. Bu sınıf, fontun iç verileriyle ilgili olmayan alanları içerir. Bu alanlar, font yerleşimini ve bazı font kaynaklarından (dosya, bellek vb.) font yüklemek için gereken diğer verileri tanımlar.

```csharp
public class FontDefinition
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [FontDefinition](fontdefinition/#constructor)(FontType, FontFileDefinition) | Tek dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_1)(FontType, FontFileDefinition[]) | Çok dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_2)(FontType, StreamSource) | Tek dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_3)(FontType, string, StreamSource) | Tek dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_6)(string, FontType, FontFileDefinition) | Tek dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_4)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition) | Çok dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_5)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition[]) | Çok dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_7)(string, FontType, string, StreamSource) | Tek dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_8)(string, string, FontType, FontFileDefinition) | Tek dosyalı Font tanımı oluşturur. |
| [FontDefinition](fontdefinition/#constructor_9)(string, string, FontType, FontFileDefinition[]) | Çok dosyalı Font tanımı oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [FileDefinitions](../../aspose.font.sources/fontdefinition/filedefinitions/) { get; } | Dosya tanımları koleksiyonunu alır. |
| virtual [FontName](../../aspose.font.sources/fontdefinition/fontname/) { get; } | Font adını döndürür. |
| virtual [FontNames](../../aspose.font.sources/fontdefinition/fontnames/) { get; } | Font adlarını bir [`MultiLanguageString`](../../aspose.font/multilanguagestring/) olarak alır. |
| [FontType](../../aspose.font.sources/fontdefinition/fonttype/) { get; } | Font tipini alır. |
| virtual [PostscriptName](../../aspose.font.sources/fontdefinition/postscriptname/) { get; } | Postscript Font adını alır. |
| [PostscriptNames](../../aspose.font.sources/fontdefinition/postscriptnames/) { get; } | Postscript Font adlarını bir [`MultiLanguageString`](../../aspose.font/multilanguagestring/) olarak alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open)(StreamSource, FontType) | Font akışı kaynağı ve font tipi için FontDefinition döndürür. |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open_1)(string, FontType) | Font dosyası ve font tipi için FontDefinition döndürür. |

### Ayrıca Bakınız

* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


