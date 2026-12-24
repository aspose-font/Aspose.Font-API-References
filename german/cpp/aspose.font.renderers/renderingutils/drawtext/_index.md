---
title: "Aspose::Font::Renderers::RenderingUtils::DrawText Methode"
linktitle: "DrawText"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Renderers::RenderingUtils::DrawText Methode. Rendern von Text in einer Bitmap. Gibt das Ergebnis im PNG-Format als Byte-Stream in C++ zurück."
type: docs
weight: 100
url: /de/cpp/aspose.font.renderers/renderingutils/drawtext/
---
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, double) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &glyphIds, double fontSize)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Schriftart](../../../aspose.font/font/) |
| glyphIds | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Text dargestellt als Array von Glyph-Identifikatoren |
| fontSize | double | [Schriftart](../../../aspose.font/font/) Größe |

### ReturnValue

Bild im PNG-Format als Byte-Stream

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, double, RenderingUtils::LineSpacingType, int32_t, int32_t) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &glyphIds, double fontSize, RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Schriftart](../../../aspose.font/font/) |
| glyphIds | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Text dargestellt als Array von Glyph-Identifikatoren |
| fontSize | double | [Schriftart](../../../aspose.font/font/) Größe |
| lineSpacingType | RenderingUtils::LineSpacingType | Typ des Zeilenabstands. Anzahl von Pixeln oder Prozentsatz der Schriftgröße |
| lineSpacingValue | int32_t | Wert des Zeilenabstands |
| maxWidth | int32_t | Maximale Breite in Pixeln für das Bild |

### ReturnValue

Bild im PNG-Format als Byte-Stream

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Enum [LineSpacingType](../linespacingtype/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::String\&, double) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::String &text, double fontSize)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Schriftart](../../../aspose.font/font/) |
| Text | const System::String\& | Text |
| fontSize | double | [Schriftart](../../../aspose.font/font/) Größe |

### ReturnValue

Bild im PNG-Format als Byte-Stream

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Class [String](../../../system/string/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::String\&, double, RenderingUtils::LineSpacingType, int32_t, int32_t) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::String &text, double fontSize, RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Schriftart](../../../aspose.font/font/) |
| Text | const System::String\& | Text |
| fontSize | double | [Schriftart](../../../aspose.font/font/) Größe |
| lineSpacingType | RenderingUtils::LineSpacingType | Typ des Zeilenabstands. Anzahl von Pixeln oder Prozentsatz der Schriftgröße |
| lineSpacingValue | int32_t | Wert des Zeilenabstands |
| maxWidth | int32_t | Maximale Breite in Pixeln für das Bild |

### ReturnValue

Bild im PNG-Format als Byte-Stream

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Class [String](../../../system/string/)
* Enum [LineSpacingType](../linespacingtype/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
