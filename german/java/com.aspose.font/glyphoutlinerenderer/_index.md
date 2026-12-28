---
title: "GlyphOutlineRenderer"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt einen Glyph‑Umriss‑Renderer dar."
type: docs
weight: 54
url: /de/java/com.aspose.font/glyphoutlinerenderer/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.GlyphRendererBase](../../com.aspose.font/glyphrendererbase)
```
public class GlyphOutlineRenderer extends GlyphRendererBase
```

Stellt einen Glyph‑Umriss‑Renderer dar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [GlyphOutlineRenderer(IGlyphOutlinePainter painter)](#GlyphOutlineRenderer-com.aspose.font.IGlyphOutlinePainter-) | Initialisiert ein neues GlyphOutlineRenderer-Objekt. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [renderGlyph(IFont font, GlyphId glyphId)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-) | Rendert Glyph. |
| [renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-) | Rendert Glyph, ein Ziel dieser überladenen \_version - zur Verwendung mit einem Glyph-Cache. |
| [renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.TransformationMatrix-) | Rendert Glyph. |
| [renderGlyph(IFont font, long glyphIndex)](#renderGlyph-com.aspose.font.IFont-long-) | Rendert Glyph |
| [renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix)](#renderGlyph-com.aspose.font.IFont-long-com.aspose.font.TransformationMatrix-) | Rendert Glyph. |
| [renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)](#renderIndependentGlyphPath-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-) | Rendert Glyph mittels eines unabhängigen Glyph-Pfads. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GlyphOutlineRenderer(IGlyphOutlinePainter painter) {#GlyphOutlineRenderer-com.aspose.font.IGlyphOutlinePainter-}
```
public GlyphOutlineRenderer(IGlyphOutlinePainter painter)
```


Initialisiert ein neues GlyphOutlineRenderer-Objekt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| painter | [IGlyphOutlinePainter](../../com.aspose.font/iglyphoutlinepainter) | Glyph-Maler. |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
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


Rendert Glyph.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Die Schriftart, die das Glyph enthält. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Physischer Glyph-Index innerhalb der Schriftart. Hinweis: Dies ist kein Unicode. |

### renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)
```


Rendert Glyph, ein Ziel dieser überladenen \_version - zur Verwendung mit einem Glyph-Cache.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Die Schriftart, die das Glyph enthält. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Physischer Glyph-Index innerhalb der Schriftart. Hinweis: Dies ist kein Unicode. |
| glyph | [Glyph](../../com.aspose.font/glyph) | Glyph zum Rendern. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Matrix, die auf Glyph-Koordinaten angewendet wird. |

### renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix)
```


Rendert Glyph.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Die Schriftart, die das Glyph enthält. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Physischer Glyph-Index innerhalb der Schriftart. Hinweis: Dies ist kein Unicode. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Matrix, die auf Glyph-Koordinaten angewendet wird. |

### renderGlyph(IFont font, long glyphIndex) {#renderGlyph-com.aspose.font.IFont-long-}
```
public void renderGlyph(IFont font, long glyphIndex)
```


Rendert Glyph

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Die Schriftart, die das Glyph enthält. |
| glyphIndex | long | Physischer Glyph-Index innerhalb der Schriftart. Hinweis: Dies ist kein Unicode. |

### renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix) {#renderGlyph-com.aspose.font.IFont-long-com.aspose.font.TransformationMatrix-}
```
public void renderGlyph(IFont font, long glyphIndex, TransformationMatrix glyphPlacementMatrix)
```


Rendert Glyph.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Die Schriftart, die das Glyph enthält. |
| glyphIndex | long | Physischer Glyph-Index innerhalb der Schriftart. Hinweis: Dies ist kein Unicode. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Matrix, die auf Glyph-Koordinaten angewendet wird. |

### renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix) {#renderIndependentGlyphPath-com.aspose.font.IFont-com.aspose.font.GlyphId-com.aspose.font.Glyph-com.aspose.font.TransformationMatrix-}
```
public void renderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, TransformationMatrix glyphPlacementMatrix)
```


Rendert Glyph mittels eines unabhängigen Glyph-Pfads. Die RenderGlyph()-Funktionsfamilie ändert den Glyph-Pfad beim Rendern. Das führt dazu, dass dieses Glyph erneut geladen werden muss. Diese \_version der Funktion ist für die Verwendung mit einem Glyph-Cache vorgesehen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | [IFont](../../com.aspose.font/ifont) | Die Schriftart, die das Glyph enthält. |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Physischer Glyph-Index innerhalb der Schriftart. Hinweis: Dies ist kein Unicode. |
| glyph | [Glyph](../../com.aspose.font/glyph) | Glyph zum Rendern. |
| glyphPlacementMatrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Matrix, die auf Glyph-Koordinaten angewendet wird. |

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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

