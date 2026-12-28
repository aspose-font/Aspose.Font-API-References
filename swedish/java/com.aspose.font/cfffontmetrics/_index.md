---
title: "CffFontMetrics"
second_title: "Aspose.Font för Java API-referens"
description: "Implementering av CFF-teckensnittsmått"
type: docs
weight: 21
url: /sv/java/com.aspose.font/cfffontmetrics/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontMetrics](../../com.aspose.font/fontmetrics)
```
public class CffFontMetrics extends FontMetrics
```

Implementering av CFF-teckensnittsmått
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAscender()](#getAscender--) | Hämtar Ascender-värdet. |
| [getAscender(double fontSize)](#getAscender-double-) | Returnerar ascender för specifik Font-storlek. |
| [getClass()](#getClass--) |  |
| [getDescender()](#getDescender--) | Hämtar Descender-värdet. |
| [getDescender(double fontSize)](#getDescender-double-) | Returnerar descender för specifik Font-storlek. |
| [getFontBBox()](#getFontBBox--) | Hämtar FontBBox-värdet. |
| [getFontMatrix()](#getFontMatrix--) | Hämtar FontMatrix-värdet. |
| [getFontMatrixForGlyph(GlyphId glyphId)](#getFontMatrixForGlyph-com.aspose.font.GlyphId-) | Beräknar transformationsmatris för glyph som anges av id. |
| [getGlyphBBox(GlyphId glyphId)](#getGlyphBBox-com.aspose.font.GlyphId-) | Returnerar glyf Bbox. |
| [getGlyphWidth(GlyphId glyphId)](#getGlyphWidth-com.aspose.font.GlyphId-) | Returnerar glyfbredd. |
| [getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)](#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-) | Returnerar kerningvärdet för glyfparet. |
| [getLineGap()](#getLineGap--) | Hämtar LineGap-värdet. |
| [getTypoAscender()](#getTypoAscender--) | Hämtar TypoAscender‑värdet. |
| [getTypoAscender(double fontSize)](#getTypoAscender-double-) | Returnerar typografisk ascender för specifik Font size. |
| [getTypoDescender()](#getTypoDescender--) | Hämtar TypoDescender‑värdet. |
| [getTypoDescender(double fontSize)](#getTypoDescender-double-) | Returnerar typografisk descender för specifik font size. |
| [getTypoLineGap()](#getTypoLineGap--) | Hämtar TypoLineGap‑värdet. |
| [getTypoLineGap(double fontSize)](#getTypoLineGap-double-) | Returnerar radavstånd för specifik Font size. |
| [getUnitsPerEM()](#getUnitsPerEM--) | Hämtar UnitsPerEM‑värdet. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | Hämtar IsFixedPitch‑värdet. |
| [measureString(String unicode, double fontSize)](#measureString-java.lang.String-double-) | Mäter sträng och returnerar strängens bredd. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAscender(double value)](#setAscender-double-) | Ställer in Ascender‑värdet. |
| [setDescender(double value)](#setDescender-double-) | Ställer in Descender‑värdet. |
| [setGlyphWidth(GlyphId glyphId, double value)](#setGlyphWidth-com.aspose.font.GlyphId-double-) |  |
| [setTypoAscender(double value)](#setTypoAscender-double-) | Ställer in TypoAscender‑värdet. |
| [setTypoDescender(double value)](#setTypoDescender-double-) | Ställer in TypoDescender‑värdet. |
| [setUnitsPerEM(long value)](#setUnitsPerEM-long-) | Ställer in UnitsPerEM‑värdet. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAscender() {#getAscender--}
```
public double getAscender()
```


Hämtar Ascender-värdet.

**Returns:**
double - Ascender‑värde.
### getAscender(double fontSize) {#getAscender-double-}
```
public double getAscender(double fontSize)
```


Returnerar ascender för specifik Font-storlek.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontSize | double | Teckenstorlek. |

**Returns:**
double - Ascender‑värde.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDescender() {#getDescender--}
```
public double getDescender()
```


Hämtar Descender-värdet.

**Returns:**
double - Descender‑värde.
### getDescender(double fontSize) {#getDescender-double-}
```
public double getDescender(double fontSize)
```


Returnerar descender för specifik Font-storlek.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontSize | double | Teckenstorlek. |

**Returns:**
double - Descender‑värde.
### getFontBBox() {#getFontBBox--}
```
public FontBBox getFontBBox()
```


Hämtar FontBBox-värdet.

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - FontBBox value.
### getFontMatrix() {#getFontMatrix--}
```
public TransformationMatrix getFontMatrix()
```


Hämtar FontMatrix-värdet.

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - FontMatrix value.
### getFontMatrixForGlyph(GlyphId glyphId) {#getFontMatrixForGlyph-com.aspose.font.GlyphId-}
```
public TransformationMatrix getFontMatrixForGlyph(GlyphId glyphId)
```


Beräknar transformationsmatris för glyph som anges av id.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyfid‑identifierare. |

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - Glyph transformation matrix.
### getGlyphBBox(GlyphId glyphId) {#getGlyphBBox-com.aspose.font.GlyphId-}
```
public FontBBox getGlyphBBox(GlyphId glyphId)
```


Returnerar glyph Bbox. Returnerar FontBBox om BBox inte var definierad för glyphen. Kan åsidosättas av specifika fontkodningsarvtagare.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyfid‑identifierare. |

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - Glyph BBox.
### getGlyphWidth(GlyphId glyphId) {#getGlyphWidth-com.aspose.font.GlyphId-}
```
public double getGlyphWidth(GlyphId glyphId)
```


Returnerar glyphbredd. Kan åsidosättas av specifika Font‑kodningsarvtagare.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyfid‑identifierare. |

**Returns:**
double - Glyfbredd.
### getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId) {#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-}
```
public double getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)
```


Returnerar kerningvärdet för glyfparet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| prevGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Första glyfen i paret. |
| nextGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Teckenstorlek. |

**Returns:**
double - Kerning‑värde.
### getLineGap() {#getLineGap--}
```
public double getLineGap()
```


Hämtar LineGap-värdet.

**Returns:**
double - LineGap‑värde.
### getTypoAscender() {#getTypoAscender--}
```
public double getTypoAscender()
```


Hämtar TypoAscender‑värdet.

**Returns:**
double - TypoAscender‑värde.
### getTypoAscender(double fontSize) {#getTypoAscender-double-}
```
public double getTypoAscender(double fontSize)
```


Returnerar typografisk ascender för specifik Font size.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontSize | double | Teckenstorlek. |

**Returns:**
double - Typografisk ascender‑värde.
### getTypoDescender() {#getTypoDescender--}
```
public double getTypoDescender()
```


Hämtar TypoDescender‑värdet.

**Returns:**
double - TypoDescender‑värde.
### getTypoDescender(double fontSize) {#getTypoDescender-double-}
```
public double getTypoDescender(double fontSize)
```


Returnerar typografisk descender för specifik font size.

param fontSize teckenstorlek.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontSize | double |  |

**Returns:**
double - Typografisk descender‑värde.
### getTypoLineGap() {#getTypoLineGap--}
```
public double getTypoLineGap()
```


Hämtar TypoLineGap‑värdet.

**Returns:**
double - TypoLineGap‑värde.
### getTypoLineGap(double fontSize) {#getTypoLineGap-double-}
```
public double getTypoLineGap(double fontSize)
```


Returnerar radavstånd för specifik Font size.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontSize | double | Teckenstorlek. |

**Returns:**
double - Line gap‑värde.
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


Hämtar UnitsPerEM‑värdet.

**Returns:**
long - UnitsPerEM‑värde.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFixedPitch() {#isFixedPitch--}
```
public boolean isFixedPitch()
```


Hämtar IsFixedPitch‑värdet.

**Returns:**
boolean - IsFixedPitch‑värde.
### measureString(String unicode, double fontSize) {#measureString-java.lang.String-double-}
```
public double measureString(String unicode, double fontSize)
```


Mäter sträng och returnerar strängens bredd.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | java.lang.String | Unicode‑sträng. |
| fontSize | double | Teckenstorlek. |

**Returns:**
double - Strängbredd.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAscender(double value) {#setAscender-double-}
```
public void setAscender(double value)
```


Ställer in Ascender‑värdet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | double | Ascender‑värde. |

### setDescender(double value) {#setDescender-double-}
```
public void setDescender(double value)
```


Ställer in Descender‑värdet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | double | Descender‑värde. |

### setGlyphWidth(GlyphId glyphId, double value) {#setGlyphWidth-com.aspose.font.GlyphId-double-}
```
public void setGlyphWidth(GlyphId glyphId, double value)
```


Ställer in glyfbredd.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) |  |
| värde | double |  |

### setTypoAscender(double value) {#setTypoAscender-double-}
```
public void setTypoAscender(double value)
```


Ställer in TypoAscender‑värdet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | double | TypoAscender‑värde. |

### setTypoDescender(double value) {#setTypoDescender-double-}
```
public void setTypoDescender(double value)
```


Ställer in TypoDescender‑värdet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | double | TypoDescender‑värde. |

### setUnitsPerEM(long value) {#setUnitsPerEM-long-}
```
public void setUnitsPerEM(long value)
```


Ställer in UnitsPerEM‑värdet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | long | UnitsPerEM‑värde. |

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

