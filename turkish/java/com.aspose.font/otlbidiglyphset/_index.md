---
title: "OtlBiDiGlyphSet"
second_title: "Aspose.Font Java için API Referansı"
description: "Tek bir metin yönüne sahip glif dizisini temsil eder."
type: docs
weight: 74
url: /tr/java/com.aspose.font/otlbidiglyphset/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.font.IOtlGlyphSequence
```
public class OtlBiDiGlyphSet implements IOtlGlyphSequence
```

Tek bir metin yönüne sahip glif dizisini temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter)](#OtlBiDiGlyphSet-com.aspose.ms.System.Collections.Generic.List-com.aspose.font.OtlContextGlyphData--com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-byte-com.aspose.font.IOtlFeaturesFilter-) |  |
| [OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String reorderedText, OtlBiDiTextUnitParams reorderedTextUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter)](#OtlBiDiGlyphSet-com.aspose.ms.System.Collections.Generic.List-com.aspose.font.OtlContextGlyphData--com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-byte-com.aspose.font.IOtlFeaturesFilter-) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getClass()](#getClass--) |  |
| [getDirection()](#getDirection--) |  |
| [getFeaturesFilter()](#getFeaturesFilter--) |  |
| [getGlyph(int index)](#getGlyph-int-) |  |
| [getGlyphCount()](#getGlyphCount--) |  |
| [getGlyphs()](#getGlyphs--) |  |
| [getLevel()](#getLevel--) |  |
| [getOriginalSlice()](#getOriginalSlice--) |  |
| [getOriginalTextUnit()](#getOriginalTextUnit--) |  |
| [getOtlContext()](#getOtlContext--) |  |
| [getReorderedText()](#getReorderedText--) |  |
| [getReorderedTextUnit()](#getReorderedTextUnit--) |  |
| [getScript()](#getScript--) |  |
| [getScriptType()](#getScriptType--) |  |
| [hashCode()](#hashCode--) |  |
| [insertRange(int index, System.Collections.Generic.IGenericEnumerable<OtlContextGlyphData> collection)](#insertRange-int-com.aspose.ms.System.Collections.Generic.IGenericEnumerable-com.aspose.font.OtlContextGlyphData--) |  |
| [isSupportedByOTL()](#isSupportedByOTL--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) |  |
| [set(int index, OtlContextGlyphData glyph)](#set-int-com.aspose.font.OtlContextGlyphData-) |  |
| [setOriginalSlice(GlyphSetSlice value)](#setOriginalSlice-com.aspose.font.GlyphSetSlice-) |  |
| [setOriginalTextUnit(OtlBiDiTextUnitParams textUnit)](#setOriginalTextUnit-com.aspose.font.OtlBiDiTextUnitParams-) |  |
| [setOtlContext(OtlTextContext value)](#setOtlContext-com.aspose.font.OtlTextContext-) |  |
| [setReorderedText(String text, OtlBiDiTextUnitParams textUnit)](#setReorderedText-java.lang.String-com.aspose.font.OtlBiDiTextUnitParams-) |  |
| [swapGlyphs(int leftIndex, int rightIndex)](#swapGlyphs-int-int-) | Glif bağlamlarını değiştirir. |
| [toString()](#toString--) |  |
| [updateGlyph(int index, OtlContextGlyphData value)](#updateGlyph-int-com.aspose.font.OtlContextGlyphData-) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter) {#OtlBiDiGlyphSet-com.aspose.ms.System.Collections.Generic.List-com.aspose.font.OtlContextGlyphData--com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-byte-com.aspose.font.IOtlFeaturesFilter-}
```
public OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter)
```


**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphContexts | com.aspose.ms.System.Collections.Generic.List<com.aspose.font.OtlContextGlyphData> |  |
| textUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |
| script | java.lang.String |  |
| scriptType | byte |  |
| featuresFilter | com.aspose.font.IOtlFeaturesFilter |  |

### OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String reorderedText, OtlBiDiTextUnitParams reorderedTextUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter) {#OtlBiDiGlyphSet-com.aspose.ms.System.Collections.Generic.List-com.aspose.font.OtlContextGlyphData--com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-byte-com.aspose.font.IOtlFeaturesFilter-}
```
public OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String reorderedText, OtlBiDiTextUnitParams reorderedTextUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter)
```


**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphContexts | com.aspose.ms.System.Collections.Generic.List<com.aspose.font.OtlContextGlyphData> |  |
| textUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |
| reorderedText | java.lang.String |  |
| reorderedTextUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |
| script | java.lang.String |  |
| scriptType | byte |  |
| featuresFilter | com.aspose.font.IOtlFeaturesFilter |  |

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
### get(int index) {#get-int-}
```
public OtlContextGlyphData get(int index)
```


Belirtilen indeksteki glifi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |

**Returns:**
[OtlContextGlyphData](../../com.aspose.font/otlcontextglyphdata)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDirection() {#getDirection--}
```
public TextDirection getDirection()
```




**Returns:**
[TextDirection](../../com.aspose.font/textdirection)
### getFeaturesFilter() {#getFeaturesFilter--}
```
public IOtlFeaturesFilter getFeaturesFilter()
```




**Returns:**
com.aspose.font.IOtlFeaturesFilter
### getGlyph(int index) {#getGlyph-int-}
```
public OtlContextGlyphData getGlyph(int index)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |

**Returns:**
[OtlContextGlyphData](../../com.aspose.font/otlcontextglyphdata)
### getGlyphCount() {#getGlyphCount--}
```
public int getGlyphCount()
```




**Returns:**
int
### getGlyphs() {#getGlyphs--}
```
public System.Collections.Generic.IGenericEnumerable<OtlContextGlyphData> getGlyphs()
```


Tüm gliflerin yinelemeli bir görünümünü döndürür.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.font.OtlContextGlyphData>
### getLevel() {#getLevel--}
```
public int getLevel()
```




**Returns:**
int
### getOriginalSlice() {#getOriginalSlice--}
```
public GlyphSetSlice getOriginalSlice()
```




**Returns:**
com.aspose.font.GlyphSetSlice
### getOriginalTextUnit() {#getOriginalTextUnit--}
```
public OtlBiDiTextUnitParams getOriginalTextUnit()
```




**Returns:**
[OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams)
### getOtlContext() {#getOtlContext--}
```
public OtlTextContext getOtlContext()
```




**Returns:**
[OtlTextContext](../../com.aspose.font/otltextcontext)
### getReorderedText() {#getReorderedText--}
```
public String getReorderedText()
```




**Returns:**
java.lang.String
### getReorderedTextUnit() {#getReorderedTextUnit--}
```
public OtlBiDiTextUnitParams getReorderedTextUnit()
```




**Returns:**
[OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams)
### getScript() {#getScript--}
```
public String getScript()
```




**Returns:**
java.lang.String
### getScriptType() {#getScriptType--}
```
public byte getScriptType()
```




**Returns:**
byte
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### insertRange(int index, System.Collections.Generic.IGenericEnumerable<OtlContextGlyphData> collection) {#insertRange-int-com.aspose.ms.System.Collections.Generic.IGenericEnumerable-com.aspose.font.OtlContextGlyphData--}
```
public void insertRange(int index, System.Collections.Generic.IGenericEnumerable<OtlContextGlyphData> collection)
```


Belirtilen indekste bir glif koleksiyonu ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |
| collection | com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.font.OtlContextGlyphData> |  |

### isSupportedByOTL() {#isSupportedByOTL--}
```
public boolean isSupportedByOTL()
```




**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```


Belirtilen indeksteki glifi kaldırır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |

### set(int index, OtlContextGlyphData glyph) {#set-int-com.aspose.font.OtlContextGlyphData-}
```
public void set(int index, OtlContextGlyphData glyph)
```


Belirtilen indeksteki glifi ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |
| glyph | [OtlContextGlyphData](../../com.aspose.font/otlcontextglyphdata) |  |

### setOriginalSlice(GlyphSetSlice value) {#setOriginalSlice-com.aspose.font.GlyphSetSlice-}
```
public void setOriginalSlice(GlyphSetSlice value)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | com.aspose.font.GlyphSetSlice |  |

### setOriginalTextUnit(OtlBiDiTextUnitParams textUnit) {#setOriginalTextUnit-com.aspose.font.OtlBiDiTextUnitParams-}
```
public void setOriginalTextUnit(OtlBiDiTextUnitParams textUnit)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| textUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |

### setOtlContext(OtlTextContext value) {#setOtlContext-com.aspose.font.OtlTextContext-}
```
public void setOtlContext(OtlTextContext value)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [OtlTextContext](../../com.aspose.font/otltextcontext) |  |

### setReorderedText(String text, OtlBiDiTextUnitParams textUnit) {#setReorderedText-java.lang.String-com.aspose.font.OtlBiDiTextUnitParams-}
```
public void setReorderedText(String text, OtlBiDiTextUnitParams textUnit)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| text | java.lang.String |  |
| textUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |

### swapGlyphs(int leftIndex, int rightIndex) {#swapGlyphs-int-int-}
```
public void swapGlyphs(int leftIndex, int rightIndex)
```


Glif bağlamlarını değiştirir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| leftIndex | int | sol glif indeksi |
| rightIndex | int | sağ glif indeksi |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### updateGlyph(int index, OtlContextGlyphData value) {#updateGlyph-int-com.aspose.font.OtlContextGlyphData-}
```
public void updateGlyph(int index, OtlContextGlyphData value)
```


Belirtilen indeksteki glifi günceller.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |
| value | [OtlContextGlyphData](../../com.aspose.font/otlcontextglyphdata) |  |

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

