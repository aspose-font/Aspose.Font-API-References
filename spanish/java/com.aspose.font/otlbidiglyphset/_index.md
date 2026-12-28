---
title: "OtlBiDiGlyphSet"
second_title: "Referencia de API de Aspose.Font para Java"
description: "Representa una secuencia de glifos con una única dirección de texto."
type: docs
weight: 74
url: /es/java/com.aspose.font/otlbidiglyphset/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.font.IOtlGlyphSequence
```
public class OtlBiDiGlyphSet implements IOtlGlyphSequence
```

Representa una secuencia de glifos con una única dirección de texto.
## Constructores

| Constructor | Descripción |
| --- | --- |
| [OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter)](#OtlBiDiGlyphSet-com.aspose.ms.System.Collections.Generic.List-com.aspose.font.OtlContextGlyphData--com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-byte-com.aspose.font.IOtlFeaturesFilter-) |  |
| [OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String reorderedText, OtlBiDiTextUnitParams reorderedTextUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter)](#OtlBiDiGlyphSet-com.aspose.ms.System.Collections.Generic.List-com.aspose.font.OtlContextGlyphData--com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-byte-com.aspose.font.IOtlFeaturesFilter-) |  |
## Métodos

| Método | Descripción |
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
| [swapGlyphs(int leftIndex, int rightIndex)](#swapGlyphs-int-int-) | Intercambia contextos de glifos. |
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
| Parámetro | Tipo | Descripción |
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
| Parámetro | Tipo | Descripción |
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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public OtlContextGlyphData get(int index)
```


Devuelve el glifo en el índice especificado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| índice | int |  |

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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| índice | int |  |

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


Devuelve una vista iterable de todos los glifos.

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


Inserta una colección de glifos en el índice especificado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| índice | int |  |
| colección | com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.font.OtlContextGlyphData> |  |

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


Elimina el glifo en el índice especificado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| índice | int |  |

### set(int index, OtlContextGlyphData glyph) {#set-int-com.aspose.font.OtlContextGlyphData-}
```
public void set(int index, OtlContextGlyphData glyph)
```


Establece el glifo en el índice especificado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| índice | int |  |
| glyph | [OtlContextGlyphData](../../com.aspose.font/otlcontextglyphdata) |  |

### setOriginalSlice(GlyphSetSlice value) {#setOriginalSlice-com.aspose.font.GlyphSetSlice-}
```
public void setOriginalSlice(GlyphSetSlice value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | com.aspose.font.GlyphSetSlice |  |

### setOriginalTextUnit(OtlBiDiTextUnitParams textUnit) {#setOriginalTextUnit-com.aspose.font.OtlBiDiTextUnitParams-}
```
public void setOriginalTextUnit(OtlBiDiTextUnitParams textUnit)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| textUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |

### setOtlContext(OtlTextContext value) {#setOtlContext-com.aspose.font.OtlTextContext-}
```
public void setOtlContext(OtlTextContext value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [OtlTextContext](../../com.aspose.font/otltextcontext) |  |

### setReorderedText(String text, OtlBiDiTextUnitParams textUnit) {#setReorderedText-java.lang.String-com.aspose.font.OtlBiDiTextUnitParams-}
```
public void setReorderedText(String text, OtlBiDiTextUnitParams textUnit)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | java.lang.String |  |
| textUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |

### swapGlyphs(int leftIndex, int rightIndex) {#swapGlyphs-int-int-}
```
public void swapGlyphs(int leftIndex, int rightIndex)
```


Intercambia contextos de glifos.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| leftIndex | int | índice de glifo izquierdo |
| rightIndex | int | índice de glifo derecho |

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


Actualiza el glifo en el índice especificado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| índice | int |  |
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

