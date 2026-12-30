---
title: "Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph method"
linktitle: "RenderGlyph"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph method. Rend le glyphe en C++."
type: docs
weight: 100
url: /fr/cpp/aspose.font.renderers/iglyphrenderer/renderglyph/
---
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Rend le glyphe.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | La police qui contient le glyphe. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice physique du glyphe dans la police. Notez que ce n'est pas un unicode. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Rend le glyphe, un objectif de cette version surchargée - à utiliser avec le cache des glyphes.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | La police qui contient le glyphe. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice physique du glyphe dans la police. Notez que ce n'est pas un unicode. |
| glyphe | const System::SharedPtr\<Glyphs::Glyph\>\& | Glyphe à rendre. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice appliquée aux coordonnées du glyphe. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Rend le glyphe.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | La police qui contient le glyphe. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice physique du glyphe dans la police. Notez que ce n'est pas un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice appliquée aux coordonnées du glyphe. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Rend le glyphe.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | La police qui contient le glyphe. |
| glyphIndex | uint32_t | Indice physique du glyphe dans la police. Notez que ce n'est pas un unicode. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Rend le glyphe.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | La police qui contient le glyphe. |
| glyphIndex | uint32_t | Indice physique du glyphe dans la police. Notez que ce n'est pas un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice appliquée aux coordonnées du glyphe. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
