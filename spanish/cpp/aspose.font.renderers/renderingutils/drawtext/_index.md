---
title: "Aspose::Font::Renderers::RenderingUtils::DrawText método"
linktitle: "DrawText"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Renderers::RenderingUtils::DrawText método. Renderizando texto en BitMap. Devuelve el resultado en formato PNG como flujo de bytes en C++."
type: docs
weight: 100
url: /es/cpp/aspose.font.renderers/renderingutils/drawtext/
---
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, double) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &glyphIds, double fontSize)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| glyphIds | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Texto representado como una matriz de identificadores de glifos |
| fontSize | double | [Font](../../../aspose.font/font/) tamaño |

### ReturnValue

Imagen en formato PNG como flujo de bytes

## Ver también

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


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| glyphIds | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Texto representado como una matriz de identificadores de glifos |
| fontSize | double | [Font](../../../aspose.font/font/) tamaño |
| lineSpacingType | RenderingUtils::LineSpacingType | Tipo de interlineado. Número de píxeles o porcentaje de la altura de la fuente |
| lineSpacingValue | int32_t | Valor del interlineado |
| maxWidth | int32_t | Ancho máximo en píxeles para la imagen |

### ReturnValue

Imagen en formato PNG como flujo de bytes

## Ver también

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


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| texto | const System::String\& | Text |
| fontSize | double | [Font](../../../aspose.font/font/) tamaño |

### ReturnValue

Imagen en formato PNG como flujo de bytes

## Ver también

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


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| texto | const System::String\& | Text |
| fontSize | double | [Font](../../../aspose.font/font/) tamaño |
| lineSpacingType | RenderingUtils::LineSpacingType | Tipo de interlineado. Número de píxeles o porcentaje de la altura de la fuente |
| lineSpacingValue | int32_t | Valor del interlineado |
| maxWidth | int32_t | Ancho máximo en píxeles para la imagen |

### ReturnValue

Imagen en formato PNG como flujo de bytes

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Class [String](../../../system/string/)
* Enum [LineSpacingType](../linespacingtype/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
