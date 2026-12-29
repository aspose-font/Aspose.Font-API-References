---
title: "OtlBiDiGlyphSet"
second_title: "Riferimento API di Aspose.Font per Java"
description: "Rappresenta una sequenza di glifi con una singola direzione del testo."
type: docs
weight: 74
url: /it/java/com.aspose.font/otlbidiglyphset/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.font.IOtlGlyphSequence
```
public class OtlBiDiGlyphSet implements IOtlGlyphSequence
```

Rappresenta una sequenza di glifi con una singola direzione del testo.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter)](#OtlBiDiGlyphSet-com.aspose.ms.System.Collections.Generic.List-com.aspose.font.OtlContextGlyphData--com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-byte-com.aspose.font.IOtlFeaturesFilter-) |  |
| [OtlBiDiGlyphSet(System.Collections.Generic.List<OtlContextGlyphData> glyphContexts, OtlBiDiTextUnitParams textUnit, String reorderedText, OtlBiDiTextUnitParams reorderedTextUnit, String script, byte scriptType, IOtlFeaturesFilter featuresFilter)](#OtlBiDiGlyphSet-com.aspose.ms.System.Collections.Generic.List-com.aspose.font.OtlContextGlyphData--com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-com.aspose.font.OtlBiDiTextUnitParams-java.lang.String-byte-com.aspose.font.IOtlFeaturesFilter-) |  |
## Metodi

| Metodo | Descrizione |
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
| [swapGlyphs(int leftIndex, int rightIndex)](#swapGlyphs-int-int-) | Scambia i contesti dei glifi. |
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
| Parametro | Tipo | Descrizione |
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
| Parametro | Tipo | Descrizione |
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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public OtlContextGlyphData get(int index)
```


Restituisce il glifo all'indice specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indice | int |  |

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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indice | int |  |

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


Restituisce una vista iterabile di tutti i glifi.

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


Inserisce una collezione di glifi all'indice specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indice | int |  |
| collezione | com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.font.OtlContextGlyphData> |  |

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


Rimuove il glifo all'indice specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indice | int |  |

### set(int index, OtlContextGlyphData glyph) {#set-int-com.aspose.font.OtlContextGlyphData-}
```
public void set(int index, OtlContextGlyphData glyph)
```


Imposta il glifo all'indice specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indice | int |  |
| glyph | [OtlContextGlyphData](../../com.aspose.font/otlcontextglyphdata) |  |

### setOriginalSlice(GlyphSetSlice value) {#setOriginalSlice-com.aspose.font.GlyphSetSlice-}
```
public void setOriginalSlice(GlyphSetSlice value)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | com.aspose.font.GlyphSetSlice |  |

### setOriginalTextUnit(OtlBiDiTextUnitParams textUnit) {#setOriginalTextUnit-com.aspose.font.OtlBiDiTextUnitParams-}
```
public void setOriginalTextUnit(OtlBiDiTextUnitParams textUnit)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| textUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |

### setOtlContext(OtlTextContext value) {#setOtlContext-com.aspose.font.OtlTextContext-}
```
public void setOtlContext(OtlTextContext value)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [OtlTextContext](../../com.aspose.font/otltextcontext) |  |

### setReorderedText(String text, OtlBiDiTextUnitParams textUnit) {#setReorderedText-java.lang.String-com.aspose.font.OtlBiDiTextUnitParams-}
```
public void setReorderedText(String text, OtlBiDiTextUnitParams textUnit)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | java.lang.String |  |
| textUnit | [OtlBiDiTextUnitParams](../../com.aspose.font/otlbiditextunitparams) |  |

### swapGlyphs(int leftIndex, int rightIndex) {#swapGlyphs-int-int-}
```
public void swapGlyphs(int leftIndex, int rightIndex)
```


Scambia i contesti dei glifi.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| leftIndex | int | indice del glifo sinistro |
| rightIndex | int | indice del glifo destro |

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


Aggiorna il glifo all'indice specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indice | int |  |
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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

