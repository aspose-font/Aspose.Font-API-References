---
title: "Méthode Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph"
linktitle: "RenderGlyph"
second_title: "Aspose.Font pour C++"
description: "Méthode Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph. Rend le glyphe en C++."
type: docs
weight: 100
url: /fr/cpp/aspose.font.renderers/glyphrendererbase/renderglyph/
---
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Rend le glyphe.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Le [Font](../../../aspose.font/font/) qui contient le glyphe. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice physique du glyphe dans le [Font](../../../aspose.font/font/). Notez que ce n'est pas un unicode. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Rend le glyphe, un objectif de cette version surchargée - à utiliser avec le cache des glyphes.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | La police qui contient le glyphe. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice physique du glyphe dans le [Font](../../../aspose.font/font/). Notez que ce n'est pas un unicode. |
| glyphe | const System::SharedPtr\<Glyphs::Glyph\>\& | Glyphe à rendre. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice appliquée aux coordonnées du glyphe. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Rend le glyphe.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Le [Font](../../../aspose.font/font/) qui contient le glyphe. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice physique du glyphe dans le [Font](../../../aspose.font/font/). Notez que ce n'est pas un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice appliquée aux coordonnées du glyphe. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Rend le glyphe.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Le [Font](../../../aspose.font/font/) qui contient le glyphe. |
| glyphIndex | uint32_t | Indice physique du glyphe dans le [Font](../../../aspose.font/font/). Notez que ce n'est pas un unicode. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Rend le glyphe.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Le [Font](../../../aspose.font/font/) qui contient le glyphe. |
| glyphIndex | uint32_t | Indice physique du glyphe dans le [Font](../../../aspose.font/font/). Notez que ce n'est pas un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice appliquée aux coordonnées du glyphe. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
