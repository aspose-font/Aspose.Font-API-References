---
title: "Type1FontMetrics"
second_title: "Referencia de API de Aspose.Font para Java"
description: "Representa métricas de fuente Type1."
type: docs
weight: 127
url: /es/java/com.aspose.font/type1fontmetrics/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontMetrics](../../com.aspose.font/fontmetrics)
```
public class Type1FontMetrics extends FontMetrics
```

Representa métricas de fuente Type1.
## Métodos

| Método | Descripción |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAscender()](#getAscender--) | Obtiene el valor del ascendente. |
| [getAscender(double fontSize)](#getAscender-double-) | Devuelve el ascender para un tamaño de fuente específico. |
| [getCapHeight()](#getCapHeight--) | Obtiene el valor de altura de mayúsculas. |
| [getClass()](#getClass--) |  |
| [getDescender()](#getDescender--) | Obtiene el valor del descendente. |
| [getDescender(double fontSize)](#getDescender-double-) | Devuelve el descender para un tamaño de fuente específico. |
| [getFontBBox()](#getFontBBox--) | Obtiene el valor de FontBBox. |
| [getFontMatrix()](#getFontMatrix--) | Obtiene la matriz de transformación de la fuente. |
| [getGlyphBBox(GlyphId glyphId)](#getGlyphBBox-com.aspose.font.GlyphId-) | Devuelve el Bbox del glifo. |
| [getGlyphWidth(GlyphId glyphId)](#getGlyphWidth-com.aspose.font.GlyphId-) | Devuelve el ancho del glifo. |
| [getItalicAngle()](#getItalicAngle--) | Obtiene el valor del ángulo cursiva. |
| [getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)](#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-) | Devuelve el valor de kerning para el par de glifos. |
| [getLineGap()](#getLineGap--) | Obtiene el valor de LineGap. |
| [getStdHW()](#getStdHW--) | Obtiene el valor StdHW. |
| [getStdVW()](#getStdVW--) | Obtiene el valor StdVW. |
| [getTypoAscender()](#getTypoAscender--) | Obtiene el valor de TypoAscender. |
| [getTypoAscender(double fontSize)](#getTypoAscender-double-) | Devuelve el ascendente tipográfico para un tamaño de Font específico. |
| [getTypoDescender()](#getTypoDescender--) | Obtiene el valor de TypoDescender. |
| [getTypoDescender(double fontSize)](#getTypoDescender-double-) | Devuelve el descendente tipográfico para un tamaño de fuente específico |
| [getTypoLineGap()](#getTypoLineGap--) | Obtiene el valor de TypoLineGap. |
| [getTypoLineGap(double fontSize)](#getTypoLineGap-double-) | Devuelve el espacio entre líneas para un tamaño de Font específico. |
| [getUnderlinePosition()](#getUnderlinePosition--) | Obtiene el valor de posición de subrayado. |
| [getUnderlineThickness()](#getUnderlineThickness--) | Obtiene el valor del grosor del subrayado. |
| [getUnitsPerEM()](#getUnitsPerEM--) | Obtiene el valor de UnitsPerEM del subrayado. |
| [getWeight()](#getWeight--) | Obtiene el peso. |
| [getXHeight()](#getXHeight--) | Obtiene el valor de XHeight. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | Obtiene el valor de IsFixedPitch. |
| [measureString(String unicode, double fontSize)](#measureString-java.lang.String-double-) | Mide la cadena y devuelve el ancho de la cadena. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAscender(double value)](#setAscender-double-) | Establece el valor de Ascender. |
| [setDescender(double value)](#setDescender-double-) | Establece el valor de Descender. |
| [setGlyphWidth(GlyphId glyphId, double value)](#setGlyphWidth-com.aspose.font.GlyphId-double-) | Establece el ancho del glifo. |
| [setTypoAscender(double value)](#setTypoAscender-double-) | Establece el valor de TypoAscender. |
| [setTypoDescender(double value)](#setTypoDescender-double-) | Establece el valor de TypoDescender. |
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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAscender() {#getAscender--}
```
public double getAscender()
```


Obtiene el valor del ascendente.

**Returns:**
double - valor de Ascender.
### getAscender(double fontSize) {#getAscender-double-}
```
public double getAscender(double fontSize)
```


Devuelve el ascender para un tamaño de fuente específico.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontSize | double | Tamaño de Font. |

**Returns:**
double - valor de Ascender.
### getCapHeight() {#getCapHeight--}
```
public double getCapHeight()
```


Obtiene el valor de altura de mayúsculas.

**Returns:**
double - valor de Cap height.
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


Obtiene el valor del descendente.

**Returns:**
double - valor de Descender.
### getDescender(double fontSize) {#getDescender-double-}
```
public double getDescender(double fontSize)
```


Devuelve el descender para un tamaño de fuente específico.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontSize | double | Tamaño de Font. |

**Returns:**
double - valor de Descender.
### getFontBBox() {#getFontBBox--}
```
public FontBBox getFontBBox()
```


Obtiene el valor de FontBBox.

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - FontBBox value.
### getFontMatrix() {#getFontMatrix--}
```
public TransformationMatrix getFontMatrix()
```


Obtiene la matriz de transformación de la fuente.

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - Font transformation matrix.
### getGlyphBBox(GlyphId glyphId) {#getGlyphBBox-com.aspose.font.GlyphId-}
```
public FontBBox getGlyphBBox(GlyphId glyphId)
```


Devuelve el Bbox del glifo. Devuelve FontBBox si BBox no fue definido para el glifo. Puede ser sobrescrito por herederos de codificación de fuente específicos.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Identificador de glifo. |

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - Glyph BBox.
### getGlyphWidth(GlyphId glyphId) {#getGlyphWidth-com.aspose.font.GlyphId-}
```
public double getGlyphWidth(GlyphId glyphId)
```


Devuelve el ancho del glifo. Puede ser sobrescrito por herederos de codificación de fuentes específicas.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Identificador de glifo. |

**Returns:**
double - ancho de Glyph.
### getItalicAngle() {#getItalicAngle--}
```
public double getItalicAngle()
```


Obtiene el valor del ángulo cursiva.

**Returns:**
double - valor del ángulo de cursiva.
### getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId) {#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-}
```
public double getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)
```


Devuelve el valor de kerning para el par de glifos.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| prevGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Primer glifo en el par. |
| nextGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Tamaño de Font. |

**Returns:**
double - valor de Kerning.
### getLineGap() {#getLineGap--}
```
public double getLineGap()
```


Obtiene el valor de LineGap.

**Returns:**
double - valor de LineGap.
### getStdHW() {#getStdHW--}
```
public double getStdHW()
```


Obtiene el valor StdHW.

**Returns:**
double - valor de StdHW.
### getStdVW() {#getStdVW--}
```
public double getStdVW()
```


Obtiene el valor StdVW.

**Returns:**
double - valor de StdVW.
### getTypoAscender() {#getTypoAscender--}
```
public double getTypoAscender()
```


Obtiene el valor de TypoAscender.

**Returns:**
double - valor de TypoAscender.
### getTypoAscender(double fontSize) {#getTypoAscender-double-}
```
public double getTypoAscender(double fontSize)
```


Devuelve el ascendente tipográfico para un tamaño de Font específico.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontSize | double | Tamaño de Font. |

**Returns:**
double - valor de ascendente tipográfico.
### getTypoDescender() {#getTypoDescender--}
```
public double getTypoDescender()
```


Obtiene el valor de TypoDescender.

**Returns:**
double - valor de TypoDescender.
### getTypoDescender(double fontSize) {#getTypoDescender-double-}
```
public double getTypoDescender(double fontSize)
```


Devuelve el descendente tipográfico para un tamaño de fuente específico

param fontSize tamaño de fuente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontSize | double |  |

**Returns:**
double - valor de descendente tipográfico.
### getTypoLineGap() {#getTypoLineGap--}
```
public double getTypoLineGap()
```


Obtiene el valor de TypoLineGap.

**Returns:**
double - valor de TypoLineGap.
### getTypoLineGap(double fontSize) {#getTypoLineGap-double-}
```
public double getTypoLineGap(double fontSize)
```


Devuelve el espacio entre líneas para un tamaño de Font específico.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontSize | double | Tamaño de Font. |

**Returns:**
double - valor de espacio de línea.
### getUnderlinePosition() {#getUnderlinePosition--}
```
public double getUnderlinePosition()
```


Obtiene el valor de posición de subrayado.

**Returns:**
double - valor de la posición del subrayado.
### getUnderlineThickness() {#getUnderlineThickness--}
```
public double getUnderlineThickness()
```


Obtiene el valor del grosor del subrayado.

**Returns:**
double - valor del grosor del subrayado.
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


Obtiene el valor de UnitsPerEM del subrayado.

**Returns:**
long - valor de Underline UnitsPerEM.
### getWeight() {#getWeight--}
```
public String getWeight()
```


Obtiene el peso.

**Returns:**
java.lang.String - Peso.
### getXHeight() {#getXHeight--}
```
public double getXHeight()
```


Obtiene el valor de XHeight.

**Returns:**
double - valor de XHeight.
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


Obtiene el valor de IsFixedPitch.

**Returns:**
boolean - valor de IsFixedPitch.
### measureString(String unicode, double fontSize) {#measureString-java.lang.String-double-}
```
public double measureString(String unicode, double fontSize)
```


Mide la cadena y devuelve el ancho de la cadena.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| unicode | java.lang.String | cadena Unicode. |
| fontSize | double | Tamaño de Font. |

**Returns:**
double - ancho de cadena.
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


Establece el valor de Ascender.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | double | valor de Ascender. |

### setDescender(double value) {#setDescender-double-}
```
public void setDescender(double value)
```


Establece el valor de Descender.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | double | valor de Descender. |

### setGlyphWidth(GlyphId glyphId, double value) {#setGlyphWidth-com.aspose.font.GlyphId-double-}
```
public void setGlyphWidth(GlyphId glyphId, double value)
```


Establece el ancho del glifo. Actualmente, lo soportado no está soportado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Identificador de glifo. |
| valor | double | Nuevo ancho. |

### setTypoAscender(double value) {#setTypoAscender-double-}
```
public void setTypoAscender(double value)
```


Establece el valor de TypoAscender.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | double | valor de TypoAscender. |

### setTypoDescender(double value) {#setTypoDescender-double-}
```
public void setTypoDescender(double value)
```


Establece el valor de TypoDescender.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | double | valor de TypoDescender. |

### setUnitsPerEM(long value) {#setUnitsPerEM-long-}
```
public void setUnitsPerEM(long value)
```


Establece el valor de UnitsPerEM.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | long |  |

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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

