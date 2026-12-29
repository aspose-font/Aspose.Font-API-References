---
title: "CffFontMetrics"
second_title: "Aspose.Font Java için API Referansı"
description: "CFF yazı tipi ölçümleri uygulaması"
type: docs
weight: 21
url: /tr/java/com.aspose.font/cfffontmetrics/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontMetrics](../../com.aspose.font/fontmetrics)
```
public class CffFontMetrics extends FontMetrics
```

CFF yazı tipi ölçümleri uygulaması
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAscender()](#getAscender--) | Ascender değerini alır. |
| [getAscender(double fontSize)](#getAscender-double-) | Belirli bir Yazı tipi boyutu için yükselticiyi döndürür. |
| [getClass()](#getClass--) |  |
| [getDescender()](#getDescender--) | Alçaltıcı değerini alır. |
| [getDescender(double fontSize)](#getDescender-double-) | Belirli bir Yazı tipi boyutu için alçaltıcıyı döndürür. |
| [getFontBBox()](#getFontBBox--) | FontBBox değerini alır. |
| [getFontMatrix()](#getFontMatrix--) | FontMatrix değerini alır. |
| [getFontMatrixForGlyph(GlyphId glyphId)](#getFontMatrixForGlyph-com.aspose.font.GlyphId-) | Belirtilen kimliğe sahip glif için dönüşüm matrisini hesaplar. |
| [getGlyphBBox(GlyphId glyphId)](#getGlyphBBox-com.aspose.font.GlyphId-) | Glif Bbox'ını döndürür. |
| [getGlyphWidth(GlyphId glyphId)](#getGlyphWidth-com.aspose.font.GlyphId-) | Glif genişliğini döndürür. |
| [getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)](#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-) | Glif çifti için kerning değerini döndürür. |
| [getLineGap()](#getLineGap--) | LineGap değerini alır. |
| [getTypoAscender()](#getTypoAscender--) | TypoAscender değerini alır. |
| [getTypoAscender(double fontSize)](#getTypoAscender-double-) | Belirli bir Yazı tipi boyutu için tipografik yükselticiyi döndürür. |
| [getTypoDescender()](#getTypoDescender--) | TypoDescender değerini alır. |
| [getTypoDescender(double fontSize)](#getTypoDescender-double-) | Belirli bir yazı tipi boyutu için tipografik alçaltıcıyı döndürür |
| [getTypoLineGap()](#getTypoLineGap--) | TypoLineGap değerini alır. |
| [getTypoLineGap(double fontSize)](#getTypoLineGap-double-) | Belirli bir Yazı tipi boyutu için satır boşluğunu döndürür. |
| [getUnitsPerEM()](#getUnitsPerEM--) | UnitsPerEM değerini alır. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | IsFixedPitch değerini alır. |
| [measureString(String unicode, double fontSize)](#measureString-java.lang.String-double-) | Dizeyi ölçer ve dize genişliğini döndürür. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAscender(double value)](#setAscender-double-) | Ascender değerini ayarlar. |
| [setDescender(double value)](#setDescender-double-) | Descender değerini ayarlar. |
| [setGlyphWidth(GlyphId glyphId, double value)](#setGlyphWidth-com.aspose.font.GlyphId-double-) |  |
| [setTypoAscender(double value)](#setTypoAscender-double-) | TypoAscender değerini ayarlar. |
| [setTypoDescender(double value)](#setTypoDescender-double-) | TypoDescender değerini ayarlar. |
| [setUnitsPerEM(long value)](#setUnitsPerEM-long-) | UnitsPerEM değerini ayarlar. |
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


Alçaltıcı değerini alır.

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


FontMatrix değerini alır.

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - FontMatrix value.
### getFontMatrixForGlyph(GlyphId glyphId) {#getFontMatrixForGlyph-com.aspose.font.GlyphId-}
```
public TransformationMatrix getFontMatrixForGlyph(GlyphId glyphId)
```


Belirtilen kimliğe sahip glif için dönüşüm matrisini hesaplar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyph tanımlayıcısı. |

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - Glyph transformation matrix.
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


Glif genişliğini döndürür. Belirli Yazı tipi kodlaması miras alanları tarafından geçersiz kılınabilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Glyph tanımlayıcısı. |

**Returns:**
double - Glyph genişliği.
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
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


UnitsPerEM değerini alır.

**Returns:**
long - UnitsPerEM değeri.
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


Glif genişliğini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) |  |
| değer | double |  |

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
| değer | long | UnitsPerEM değeri. |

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

