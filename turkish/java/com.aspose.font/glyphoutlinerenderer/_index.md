---
title: "GlyphOutlineRenderer"
second_title: "Aspose.Font Java için API Referansı"
description: "Glif kontur renderleyicisini temsil eder."
type: docs
weight: 54
url: /tr/java/com.aspose.font/glyphoutlinerenderer/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.GlyphRendererBase](../../com.aspose.font/glyphrendererbase)
```
public class GlyphOutlineRenderer extends GlyphRendererBase
```

Glif kontur renderleyicisini temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [GlyphOutlineRenderer(IGlyphOutlinePainter painter)](#GlyphOutlineRenderer-com.aspose.font.IGlyphOutlinePainter-) | Yeni GlyphOutlineRenderer nesnesini başlatır. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [renderGlyph(IFont font, GlyphId glyphId)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-) | glyph'ı render eder. |
| [renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-) | glyph'ı render eder, bu aşırı yüklenmiş \_version'ın amacı - glyph'lar için önbellekle birlikte kullanılmak üzere. |
| [renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.TransformationMatrix-) | glyph'ı render eder. |
| [renderGlyph(IFont font, long glyphIndex)](#renderGlyph-com.aspose.font.IFont-long-) | glyph'ı render eder |
| [renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-long-com.aspose.font.TransformationMatrix-) | glyph'ı render eder. |
| [renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)](#renderIndependentGlyphPath-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-) | Bağımsız glif yolu kullanarak glifi render eder. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GlyphOutlineRenderer(IGlyphOutlinePainter painter) {#GlyphOutlineRenderer-com.aspose.font.IGlyphOutlinePainter-}
```
public GlyphOutlineRenderer(IGlyphOutlinePainter painter)
```


Yeni GlyphOutlineRenderer nesnesini başlatır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| painter | [IGlyphOutlinePainter](../../com.aspose.font/iglyphoutlinepainter) | Glif boyacısı. |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### renderGlyph(IFont font, GlyphId glyphId) {#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-}
```
public void renderGlyph(IFont font, GlyphId glyphId)
```


glyph'ı render eder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Glifi içeren Font. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Font içinde fiziksel glif indeksi. Bunun bir Unicode olmadığını unutmayın. |

### renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)
```


glyph'ı render eder, bu aşırı yüklenmiş \_version'ın amacı - glyph'lar için önbellekle birlikte kullanılmak üzere.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Glifi içeren Font. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Font içinde fiziksel glif indeksi. Bunun bir Unicode olmadığını unutmayın. |
| glyph | [Glyph](../../com.aspose.font/glyph) | Render edilecek glif. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Glif koordinatlarına uygulanan matris. |

### renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix)
```


glyph'ı render eder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Glifi içeren Font. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Font içinde fiziksel glif indeksi. Bunun bir Unicode olmadığını unutmayın. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Glif koordinatlarına uygulanan matris. |

### renderGlyph(IFont font, long glyphIndex) {#renderGlyph-com.aspose.font.IFont-long-}
```
public void renderGlyph(IFont font, long glyphIndex)
```


glyph'ı render eder

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Glifi içeren Font. |
| glyphIndex | long | Font içinde fiziksel glif indeksi. Bunun bir Unicode olmadığını unutmayın. |

### renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-long-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix)
```


glyph'ı render eder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Glifi içeren Font. |
| glyphIndex | long | Font içinde fiziksel glif indeksi. Bunun bir Unicode olmadığını unutmayın. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Glif koordinatlarına uygulanan matris. |

### renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix) {#renderIndependentGlyphPath-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-}
```
public void renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)
```


Bağımsız glif yolu kullanarak glifi render eder. RenderGlyph() fonksiyon ailesi, render sırasında glif yolunu değiştirir. Bu da glifi tekrar yükleme ihtiyacına yol açar. Bu fonksiyon, glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden çok kez yeniden kullanılabilir. Bu \_version fonksiyonu, glif önbelleğiyle kullanılmak üzere tasarlanmıştır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Glifi içeren Font. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Font içinde fiziksel glif indeksi. Bunun bir Unicode olmadığını unutmayın. |
| glyph | [Glyph](../../com.aspose.font/glyph) | Render edilecek glif. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Glif koordinatlarına uygulanan matris. |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

