---
title: "GlyphOutlineRenderer"
second_title: "Aspose.Font för Java API-referens"
description: "Representerar en glyfkonturrenderare."
type: docs
weight: 54
url: /sv/java/com.aspose.font/glyphoutlinerenderer/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.GlyphRendererBase](../../com.aspose.font/glyphrendererbase)
```
public class GlyphOutlineRenderer extends GlyphRendererBase
```

Representerar en glyfkonturrenderare.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [GlyphOutlineRenderer(IGlyphOutlinePainter painter)](#GlyphOutlineRenderer-com.aspose.font.IGlyphOutlinePainter-) | Initierar ett nytt  GlyphOutlineRenderer  -objekt. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [renderGlyph(IFont font, GlyphId glyphId)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-) | Renderar glyph. |
| [renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-) | Renderar glyph, ett mål med denna överlagrade \_version - att användas med cache för glyphs. |
| [renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.TransformationMatrix-) | Renderar glyph. |
| [renderGlyph(IFont font, long glyphIndex)](#renderGlyph-com.aspose.font.IFont-long-) | Renderar glyph |
| [renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-long-com.aspose.font.TransformationMatrix-) | Renderar glyph. |
| [renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)](#renderIndependentGlyphPath-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-) | Renderar glyph med en oberoende glyph-sökväg. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GlyphOutlineRenderer(IGlyphOutlinePainter painter) {#GlyphOutlineRenderer-com.aspose.font.IGlyphOutlinePainter-}
```
public GlyphOutlineRenderer(IGlyphOutlinePainter painter)
```


Initierar ett nytt  GlyphOutlineRenderer  -objekt.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| painter | [IGlyphOutlinePainter](../../com.aspose.font/iglyphoutlinepainter) | Glyfmålare. |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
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


Renderar glyph.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Fonten som innehåller glyphen. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Fysisk glyph-index i Font. Observera att detta inte är en unicode. |

### renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)
```


Renderar glyph, ett mål med denna överlagrade \_version - att användas med cache för glyphs.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Fonten som innehåller glyphen. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Fysisk glyph-index i Font. Observera att detta inte är en unicode. |
| glyph | [Glyph](../../com.aspose.font/glyph) | Glyph att rendera. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Matris som tillämpas på glyph-koordinater. |

### renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix)
```


Renderar glyph.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Fonten som innehåller glyphen. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Fysisk glyph-index i Font. Observera att detta inte är en unicode. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Matris som tillämpas på glyph-koordinater. |

### renderGlyph(IFont font, long glyphIndex) {#renderGlyph-com.aspose.font.IFont-long-}
```
public void renderGlyph(IFont font, long glyphIndex)
```


Renderar glyph

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Fonten som innehåller glyphen. |
| glyphIndex | long | Fysisk glyph-index i Font. Observera att detta inte är en unicode. |

### renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-long-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix)
```


Renderar glyph.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Fonten som innehåller glyphen. |
| glyphIndex | long | Fysisk glyph-index i Font. Observera att detta inte är en unicode. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Matris som tillämpas på glyph-koordinater. |

### renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix) {#renderIndependentGlyphPath-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-}
```
public void renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)
```


Renderar glyph med en oberoende glyph-sökväg. RenderGlyph()-funktionsfamiljen ändrar glyph-sökvägen vid rendering. Detta leder till att glyphen måste laddas om igen. Denna \_version av funktionen är avsedd för användning med cache för glyphs.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Fonten som innehåller glyphen. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Fysisk glyph-index i Font. Observera att detta inte är en unicode. |
| glyph | [Glyph](../../com.aspose.font/glyph) | Glyph att rendera. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Matris som tillämpas på glyph-koordinater. |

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

