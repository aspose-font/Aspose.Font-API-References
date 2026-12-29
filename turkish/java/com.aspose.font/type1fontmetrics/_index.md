---
title: "Type1FontMetrics"
second_title: "Aspose.Font Java için API Referansı"
description: "Type1 Yazı tipi ölçümlerini temsil eder."
type: docs
weight: 127
url: /tr/java/com.aspose.font/type1fontmetrics/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontMetrics](../../com.aspose.font/fontmetrics)
```
public class Type1FontMetrics extends FontMetrics
```

Type1 Yazı tipi ölçümlerini temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAscender()](#getAscender--) | Ascender değerini alır. |
| [getAscender(double fontSize)](#getAscender-double-) | Belirli bir Yazı tipi boyutu için yükselticiyi döndürür. |
| [getCapHeight()](#getCapHeight--) | Cap yüksekliği değerini alır. |
| [getClass()](#getClass--) |  |
| [getDescender()](#getDescender--) | Descender değerini alır. |
| [getDescender(double fontSize)](#getDescender-double-) | Belirli bir Yazı tipi boyutu için alçaltıcıyı döndürür. |
| [getFontBBox()](#getFontBBox--) | FontBBox değerini alır. |
| [getFontMatrix()](#getFontMatrix--) | Yazı tipi dönüşüm matrisini alır. |
| [getGlyphBBox(GlyphId glyphId)](#getGlyphBBox-com.aspose.font.GlyphId-) | Glif Bbox'ını döndürür. |
| [getGlyphWidth(GlyphId glyphId)](#getGlyphWidth-com.aspose.font.GlyphId-) | Glif genişliğini döndürür. |
| [getItalicAngle()](#getItalicAngle--) | İtalik açı değerini alır. |
| [getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)](#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-) | Glif çifti için kerning değerini döndürür. |
| [getLineGap()](#getLineGap--) | LineGap değerini alır. |
| [getStdHW()](#getStdHW--) | StdHW değerini alır. |
| [getStdVW()](#getStdVW--) | StdVW değerini alır. |
| [getTypoAscender()](#getTypoAscender--) | TypoAscender değerini alır. |
| [getTypoAscender(double fontSize)](#getTypoAscender-double-) | Belirli bir Yazı tipi boyutu için tipografik yükselticiyi döndürür. |
| [getTypoDescender()](#getTypoDescender--) | TypoDescender değerini alır. |
| [getTypoDescender(double fontSize)](#getTypoDescender-double-) | Belirli bir yazı tipi boyutu için tipografik alçaltıcıyı döndürür |
| [getTypoLineGap()](#getTypoLineGap--) | TypoLineGap değerini alır. |
| [getTypoLineGap(double fontSize)](#getTypoLineGap-double-) | Belirli bir Yazı tipi boyutu için satır boşluğunu döndürür. |
| [getUnderlinePosition()](#getUnderlinePosition--) | Alt çizgi konum değerini alır. |
| [getUnderlineThickness()](#getUnderlineThickness--) | Alt çizgi kalınlık değerini alır. |
| [getUnitsPerEM()](#getUnitsPerEM--) | Alt çizgi UnitsPerEM değerini alır. |
| [getWeight()](#getWeight--) | Ağırlığı alır. |
| [getXHeight()](#getXHeight--) | XHeight değerini alır. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | IsFixedPitch değerini alır. |
| [measureString(String unicode, double fontSize)](#measureString-java.lang.String-double-) | Dizeyi ölçer ve dize genişliğini döndürür. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAscender(double value)](#setAscender-double-) | Ascender değerini ayarlar. |
| [setDescender(double value)](#setDescender-double-) | Descender değerini ayarlar. |
| [setGlyphWidth(GlyphId glyphId, double value)](#setGlyphWidth-com.aspose.font.GlyphId-double-) | Glif genişliğini ayarlar. |
| [setTypoAscender(double value)](#setTypoAscender-double-) | TypoAscender değerini ayarlar. |
| [setTypoDescender(double value)](#setTypoDescender-double-) | TypoDescender değerini ayarlar. |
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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAscender() {#getAscender--}
```
public double getAscender()
```


Ascender değerini alır.

**Returns:**
double - Ascender değeri.
### getAscender(double fontSize) {#getAscender-double-}
```
public double getAscender(double fontSize)
```


Belirli bir Yazı tipi boyutu için yükselticiyi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontSize | double | Yazı tipi boyutu. |

**Returns:**
double - Ascender değeri.
### getCapHeight() {#getCapHeight--}
```
public double getCapHeight()
```


Cap yüksekliği değerini alır.

**Returns:**
double - Cap yüksekliği değeri.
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


Descender değerini alır.

**Returns:**
double - Descender değeri.
### getDescender(double fontSize) {#getDescender-double-}
```
public double getDescender(double fontSize)
```


Belirli bir Yazı tipi boyutu için alçaltıcıyı döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontSize | double | Yazı tipi boyutu. |

**Returns:**
double - Descender değeri.
### getFontBBox() {#getFontBBox--}
```
public FontBBox getFontBBox()
```


FontBBox değerini alır.

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - FontBBox value.
### getFontMatrix() {#getFontMatrix--}
```
public TransformationMatrix getFontMatrix()
```


Yazı tipi dönüşüm matrisini alır.

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - Font transformation matrix.
### getGlyphBBox(GlyphId glyphId) {#getGlyphBBox-com.aspose.font.GlyphId-}
```
public FontBBox getGlyphBBox(GlyphId glyphId)
```


Glyph Bbox döndürür. Glyph için BBox tanımlı değilse FontBBox döndürür. Belirli font kodlaması miras alanları tarafından geçersiz kılınabilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyph tanımlayıcısı. |

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - Glyph BBox.
### getGlyphWidth(GlyphId glyphId) {#getGlyphWidth-com.aspose.font.GlyphId-}
```
public double getGlyphWidth(GlyphId glyphId)
```


Glif genişliğini döndürür. Belirli yazı tipi kodlaması miras alanları tarafından geçersiz kılınabilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyph tanımlayıcısı. |

**Returns:**
double - Glyph genişliği.
### getItalicAngle() {#getItalicAngle--}
```
public double getItalicAngle()
```


İtalik açı değerini alır.

**Returns:**
double - İtalik açı değeri.
### getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId) {#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-}
```
public double getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)
```


Glif çifti için kerning değerini döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| prevGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Çifttaki ilk glyph. |
| nextGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Yazı tipi boyutu. |

**Returns:**
double - Kerning değeri.
### getLineGap() {#getLineGap--}
```
public double getLineGap()
```


LineGap değerini alır.

**Returns:**
double - LineGap değeri.
### getStdHW() {#getStdHW--}
```
public double getStdHW()
```


StdHW değerini alır.

**Returns:**
double - StdHW değeri.
### getStdVW() {#getStdVW--}
```
public double getStdVW()
```


StdVW değerini alır.

**Returns:**
double - StdVW değeri.
### getTypoAscender() {#getTypoAscender--}
```
public double getTypoAscender()
```


TypoAscender değerini alır.

**Returns:**
double - TypoAscender değeri.
### getTypoAscender(double fontSize) {#getTypoAscender-double-}
```
public double getTypoAscender(double fontSize)
```


Belirli bir Yazı tipi boyutu için tipografik yükselticiyi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontSize | double | Yazı tipi boyutu. |

**Returns:**
double - Tipografik ascender değeri.
### getTypoDescender() {#getTypoDescender--}
```
public double getTypoDescender()
```


TypoDescender değerini alır.

**Returns:**
double - TypoDescender değeri.
### getTypoDescender(double fontSize) {#getTypoDescender-double-}
```
public double getTypoDescender(double fontSize)
```


Belirli bir yazı tipi boyutu için tipografik alçaltıcıyı döndürür

param fontSize Yazı tipi boyutu.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontSize | double |  |

**Returns:**
double - Tipografik descender değeri.
### getTypoLineGap() {#getTypoLineGap--}
```
public double getTypoLineGap()
```


TypoLineGap değerini alır.

**Returns:**
double - TypoLineGap değeri.
### getTypoLineGap(double fontSize) {#getTypoLineGap-double-}
```
public double getTypoLineGap(double fontSize)
```


Belirli bir Yazı tipi boyutu için satır boşluğunu döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontSize | double | Yazı tipi boyutu. |

**Returns:**
double - Line gap değeri.
### getUnderlinePosition() {#getUnderlinePosition--}
```
public double getUnderlinePosition()
```


Alt çizgi konum değerini alır.

**Returns:**
double - Alt çizgi konum değeri.
### getUnderlineThickness() {#getUnderlineThickness--}
```
public double getUnderlineThickness()
```


Alt çizgi kalınlık değerini alır.

**Returns:**
double - Alt çizgi kalınlık değeri.
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


Alt çizgi UnitsPerEM değerini alır.

**Returns:**
long - Alt çizgi UnitsPerEM değeri.
### getWeight() {#getWeight--}
```
public String getWeight()
```


Ağırlığı alır.

**Returns:**
java.lang.String - Ağırlık.
### getXHeight() {#getXHeight--}
```
public double getXHeight()
```


XHeight değerini alır.

**Returns:**
double - XHeight değeri.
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


IsFixedPitch değerini alır.

**Returns:**
boolean - IsFixedPitch değeri.
### measureString(String unicode, double fontSize) {#measureString-java.lang.String-double-}
```
public double measureString(String unicode, double fontSize)
```


Dizeyi ölçer ve dize genişliğini döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| unicode | java.lang.String | Unicode dizesi. |
| fontSize | double | Yazı tipi boyutu. |

**Returns:**
double - Dize genişliği.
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


Ascender değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | Ascender değeri. |

### setDescender(double value) {#setDescender-double-}
```
public void setDescender(double value)
```


Descender değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | Descender değeri. |

### setGlyphWidth(GlyphId glyphId, double value) {#setGlyphWidth-com.aspose.font.GlyphId-double-}
```
public void setGlyphWidth(GlyphId glyphId, double value)
```


Glyph genişliğini ayarlar. Şu anda desteklenen desteklenmiyor.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyph tanımlayıcısı. |
| değer | double | Yeni genişlik. |

### setTypoAscender(double value) {#setTypoAscender-double-}
```
public void setTypoAscender(double value)
```


TypoAscender değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | TypoAscender değeri. |

### setTypoDescender(double value) {#setTypoDescender-double-}
```
public void setTypoDescender(double value)
```


TypoDescender değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | TypoDescender değeri. |

### setUnitsPerEM(long value) {#setUnitsPerEM-long-}
```
public void setUnitsPerEM(long value)
```


UnitsPerEM değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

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

