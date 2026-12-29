---
title: "Aspose::Font::Font::Open Methode"
linktitle: "Open"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Font::Open Methode. Öffnet eine Font unter Verwendung des Font‑Typs und des Font‑Daten‑Byte‑Arrays in C++."
type: docs
weight: 2400
url: /de/cpp/aspose.font/font/open/
---
## Font::Open(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) method


Öffnet eine Schriftart mithilfe des Schriftarttyps und eines Byte‑Arrays mit Schriftartdaten.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../)‑Typ. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Byte-Array zum Laden der Schriftart. |

### ReturnValue

[Font](../) loaded.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Öffnet eine Schriftart mithilfe des Schriftarttyps und einer Datenstromquelle.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../)‑Typ. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Stream-Quelle für die Schriftart. |

### ReturnValue

[Font](../) loaded.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::String\&) method


Öffnet eine Schriftart mithilfe des Schriftarttyps und des Schriftartdateinamens.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::String &fileName)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../)‑Typ. |
| fileName | const System::String\& | [Font](../)‑Dateiname. |

### ReturnValue

[Font](../) loaded.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) method


Öffnet eine Schriftart mithilfe eines FontDefinition‑Objekts.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(const System::SharedPtr<Aspose::Font::Sources::FontDefinition> &fontDefinition)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\& | [Font](../)‑Definitionsobjekt. |

### ReturnValue

[Font](../) loaded.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
