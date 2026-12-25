---
title: "Aspose::Font::FontFactory::Open Methode"
linktitle: "Open"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::FontFactory::Open Methode. Öffnet eine Schriftart unter Verwendung des FontDefinition-Objekts in C++."
type: docs
weight: 200
url: /de/cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


Öffnet eine Schriftart mithilfe eines FontDefinition‑Objekts.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | [Font](../../font/) Definitionsobjekt. |

### ReturnValue

[Font](../../font/) loaded.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


Öffnet eine Schriftart mithilfe des Schriftarttyps und eines Byte‑Arrays mit Schriftartdaten.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) Typ. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Byte-Array zum Laden der Schriftart. |

### ReturnValue

[Font](../../font/) loaded.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Öffnet eine Schriftart mithilfe des Schriftarttyps und einer Datenstromquelle.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) Typ. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Stream-Quelle für die Schriftart. |

### ReturnValue

[Font](../../font/) loaded.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


Öffnet eine Schriftart mithilfe des Schriftarttyps und des Schriftartdateinamens.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) Typ. |
| fileName | const System::String\& | [Font](../../font/) Dateiname. |

### ReturnValue

[Font](../../font/) loaded.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
