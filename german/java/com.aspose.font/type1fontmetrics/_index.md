---
title: "Type1FontMetrics"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt Type1-Schriftartmetriken dar."
type: docs
weight: 127
url: /de/java/com.aspose.font/type1fontmetrics/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontMetrics](../../com.aspose.font/fontmetrics)
```
public class Type1FontMetrics extends FontMetrics
```

Stellt Type1-Schriftartmetriken dar.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAscender()](#getAscender--) | Gibt den Ascender-Wert zurück. |
| [getAscender(double fontSize)](#getAscender-double-) | Gibt den Ascender für eine bestimmte Schriftgröße zurück. |
| [getCapHeight()](#getCapHeight--) | Gibt den Wert der Cap‑Höhe zurück. |
| [getClass()](#getClass--) |  |
| [getDescender()](#getDescender--) | Gibt den Descender-Wert zurück. |
| [getDescender(double fontSize)](#getDescender-double-) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| [getFontBBox()](#getFontBBox--) | Liefert den FontBBox‑Wert. |
| [getFontMatrix()](#getFontMatrix--) | Gibt die Font‑Transformationsmatrix zurück. |
| [getGlyphBBox(GlyphId glyphId)](#getGlyphBBox-com.aspose.font.GlyphId-) | Gibt das Glyph‑Bbox zurück. |
| [getGlyphWidth(GlyphId glyphId)](#getGlyphWidth-com.aspose.font.GlyphId-) | Gibt die Glyph‑Breite zurück. |
| [getItalicAngle()](#getItalicAngle--) | Gibt den Wert des Kursivwinkels zurück. |
| [getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)](#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-) | Gibt den Kerning‑Wert für das Glyph‑Paar zurück. |
| [getLineGap()](#getLineGap--) | Liefert den LineGap‑Wert. |
| [getStdHW()](#getStdHW--) | Gibt den StdHW‑Wert zurück. |
| [getStdVW()](#getStdVW--) | Gibt den StdVW‑Wert zurück. |
| [getTypoAscender()](#getTypoAscender--) | Liest den TypoAscender-Wert. |
| [getTypoAscender(double fontSize)](#getTypoAscender-double-) | Gibt den typografischen Ascender für eine bestimmte Font-Größe zurück. |
| [getTypoDescender()](#getTypoDescender--) | Liest den TypoDescender-Wert. |
| [getTypoDescender(double fontSize)](#getTypoDescender-double-) | Gibt den typografischen Descender für eine bestimmte Font-Größe zurück. |
| [getTypoLineGap()](#getTypoLineGap--) | Liest den TypoLineGap-Wert. |
| [getTypoLineGap(double fontSize)](#getTypoLineGap-double-) | Gibt den Zeilenabstand für eine bestimmte Font-Größe zurück. |
| [getUnderlinePosition()](#getUnderlinePosition--) | Gibt den Wert der Unterstreichungsposition zurück. |
| [getUnderlineThickness()](#getUnderlineThickness--) | Gibt den Wert der Unterstreichungsstärke zurück. |
| [getUnitsPerEM()](#getUnitsPerEM--) | Gibt den Wert der Unterstreichungs‑UnitsPerEM zurück. |
| [getWeight()](#getWeight--) | Gibt das Gewicht zurück. |
| [getXHeight()](#getXHeight--) | Gibt den X‑Höhenwert zurück. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | Liest den IsFixedPitch-Wert. |
| [measureString(String unicode, double fontSize)](#measureString-java.lang.String-double-) | Misst die Zeichenkette und gibt die Zeichenkettenbreite zurück. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAscender(double value)](#setAscender-double-) | Setzt den Ascender-Wert. |
| [setDescender(double value)](#setDescender-double-) | Setzt den Descender-Wert. |
| [setGlyphWidth(GlyphId glyphId, double value)](#setGlyphWidth-com.aspose.font.GlyphId-double-) | Setzt die Glyphenbreite. |
| [setTypoAscender(double value)](#setTypoAscender-double-) | Setzt den TypoAscender-Wert. |
| [setTypoDescender(double value)](#setTypoDescender-double-) | Setzt den TypoDescender-Wert. |
| [setUnitsPerEM(long value)](#setUnitsPerEM-long-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAscender() {#getAscender--}
```
public double getAscender()
```


Gibt den Ascender-Wert zurück.

**Returns:**
double - Ascender-Wert.
### getAscender(double fontSize) {#getAscender-double-}
```
public double getAscender(double fontSize)
```


Gibt den Ascender für eine bestimmte Schriftgröße zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontSize | double | Schriftgröße. |

**Returns:**
double - Ascender-Wert.
### getCapHeight() {#getCapHeight--}
```
public double getCapHeight()
```


Gibt den Wert der Cap‑Höhe zurück.

**Returns:**
double - Cap‑Höhenwert.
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


Gibt den Descender-Wert zurück.

**Returns:**
double - Descender-Wert.
### getDescender(double fontSize) {#getDescender-double-}
```
public double getDescender(double fontSize)
```


Gibt den Descender für eine bestimmte Schriftgröße zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontSize | double | Schriftgröße. |

**Returns:**
double - Descender-Wert.
### getFontBBox() {#getFontBBox--}
```
public FontBBox getFontBBox()
```


Liefert den FontBBox‑Wert.

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - FontBBox value.
### getFontMatrix() {#getFontMatrix--}
```
public TransformationMatrix getFontMatrix()
```


Gibt die Font‑Transformationsmatrix zurück.

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - Font transformation matrix.
### getGlyphBBox(GlyphId glyphId) {#getGlyphBBox-com.aspose.font.GlyphId-}
```
public FontBBox getGlyphBBox(GlyphId glyphId)
```


Gibt das Glyph Bbox zurück. Gibt FontBBox zurück, wenn BBox für die Glyphe nicht definiert war. Kann von spezifischen Font-Encoding-Erben überschrieben werden.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyph-Identifikator. |

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - Glyph BBox.
### getGlyphWidth(GlyphId glyphId) {#getGlyphWidth-com.aspose.font.GlyphId-}
```
public double getGlyphWidth(GlyphId glyphId)
```


Gibt die Glyphenbreite zurück. Kann von spezifischen Schriftart‑Kodierungs‑Erben überschrieben werden.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyph-Identifikator. |

**Returns:**
double - Glyphenbreite.
### getItalicAngle() {#getItalicAngle--}
```
public double getItalicAngle()
```


Gibt den Wert des Kursivwinkels zurück.

**Returns:**
double - Kursivwinkelwert.
### getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId) {#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-}
```
public double getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)
```


Gibt den Kerning‑Wert für das Glyph‑Paar zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| prevGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Erste Glyphe im Paar. |
| nextGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Schriftgröße. |

**Returns:**
double - Kerning-Wert.
### getLineGap() {#getLineGap--}
```
public double getLineGap()
```


Liefert den LineGap‑Wert.

**Returns:**
double - LineGap-Wert.
### getStdHW() {#getStdHW--}
```
public double getStdHW()
```


Gibt den StdHW‑Wert zurück.

**Returns:**
double - StdHW‑Wert.
### getStdVW() {#getStdVW--}
```
public double getStdVW()
```


Gibt den StdVW‑Wert zurück.

**Returns:**
double - StdVW‑Wert.
### getTypoAscender() {#getTypoAscender--}
```
public double getTypoAscender()
```


Liest den TypoAscender-Wert.

**Returns:**
double - TypoAscender-Wert.
### getTypoAscender(double fontSize) {#getTypoAscender-double-}
```
public double getTypoAscender(double fontSize)
```


Gibt den typografischen Ascender für eine bestimmte Font-Größe zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontSize | double | Schriftgröße. |

**Returns:**
double - Typographic ascender-Wert.
### getTypoDescender() {#getTypoDescender--}
```
public double getTypoDescender()
```


Liest den TypoDescender-Wert.

**Returns:**
double - TypoDescender-Wert.
### getTypoDescender(double fontSize) {#getTypoDescender-double-}
```
public double getTypoDescender(double fontSize)
```


Gibt den typografischen Descender für eine bestimmte Font-Größe zurück.

param fontSize Schriftgröße.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontSize | double |  |

**Returns:**
double - Typographic descender-Wert.
### getTypoLineGap() {#getTypoLineGap--}
```
public double getTypoLineGap()
```


Liest den TypoLineGap-Wert.

**Returns:**
double - TypoLineGap-Wert.
### getTypoLineGap(double fontSize) {#getTypoLineGap-double-}
```
public double getTypoLineGap(double fontSize)
```


Gibt den Zeilenabstand für eine bestimmte Font-Größe zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontSize | double | Schriftgröße. |

**Returns:**
double - Line gap-Wert.
### getUnderlinePosition() {#getUnderlinePosition--}
```
public double getUnderlinePosition()
```


Gibt den Wert der Unterstreichungsposition zurück.

**Returns:**
double - Unterstreichungspositionswert.
### getUnderlineThickness() {#getUnderlineThickness--}
```
public double getUnderlineThickness()
```


Gibt den Wert der Unterstreichungsstärke zurück.

**Returns:**
double - Unterstreichungsstärkewert.
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


Gibt den Wert der Unterstreichungs‑UnitsPerEM zurück.

**Returns:**
long - Unterstreichungs‑UnitsPerEM‑Wert.
### getWeight() {#getWeight--}
```
public String getWeight()
```


Gibt das Gewicht zurück.

**Returns:**
java.lang.String - Gewicht.
### getXHeight() {#getXHeight--}
```
public double getXHeight()
```


Gibt den X‑Höhenwert zurück.

**Returns:**
double - XHeight-Wert.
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


Liest den IsFixedPitch-Wert.

**Returns:**
boolean - IsFixedPitch-Wert.
### measureString(String unicode, double fontSize) {#measureString-java.lang.String-double-}
```
public double measureString(String unicode, double fontSize)
```


Misst die Zeichenkette und gibt die Zeichenkettenbreite zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| unicode | java.lang.String | Unicode-Zeichenkette. |
| fontSize | double | Schriftgröße. |

**Returns:**
double - String-Breite.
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


Setzt den Ascender-Wert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | double | Ascender-Wert. |

### setDescender(double value) {#setDescender-double-}
```
public void setDescender(double value)
```


Setzt den Descender-Wert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | double | Descender-Wert. |

### setGlyphWidth(GlyphId glyphId, double value) {#setGlyphWidth-com.aspose.font.GlyphId-double-}
```
public void setGlyphWidth(GlyphId glyphId, double value)
```


Setzt die Glyphenbreite. Derzeit unterstützte ist nicht unterstützt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyph-Identifikator. |
| Wert | double | Neue Breite. |

### setTypoAscender(double value) {#setTypoAscender-double-}
```
public void setTypoAscender(double value)
```


Setzt den TypoAscender-Wert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | double | TypoAscender-Wert. |

### setTypoDescender(double value) {#setTypoDescender-double-}
```
public void setTypoDescender(double value)
```


Setzt den TypoDescender-Wert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | double | TypoDescender-Wert. |

### setUnitsPerEM(long value) {#setUnitsPerEM-long-}
```
public void setUnitsPerEM(long value)
```


Setzt den UnitsPerEM-Wert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | long |  |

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

