---
title: "CffEncoding"
second_title: "Aspose.Font för Java API-referens"
description: "Representerar CFF _font-kodning."
type: docs
weight: 18
url: /sv/java/com.aspose.font/cffencoding/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.IFontEncoding](../../com.aspose.font/ifontencoding), [com.aspose.font.ISupportsNameAddressing](../../com.aspose.font/isupportsnameaddressing)
```
public class CffEncoding implements IFontEncoding, ISupportsNameAddressing
```

Representerar CFF \_font-kodning.
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [decodeToGid(long charCode)](#decodeToGid-long-) | Hämtar Gid för angiven charCode. |
| [decodeToGidParameterized(IEncodingParameters parameters, long charCode)](#decodeToGidParameterized-com.aspose.font.IEncodingParameters-long-) | Parametriserad avkodningsmetod. |
| [encode(long gid, long charCode)](#encode-long-long-) | Kodar glyphen. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getNameToCharCodeIndex()](#getNameToCharCodeIndex--) | Returnerar namn till teckenkodningskarta. |
| [getNameToGidIndex()](#getNameToGidIndex--) | Returnerar namn till teckenkodningskarta. |
| [getNameToSidIndex()](#getNameToSidIndex--) | Returnerar namn till teckenkodningskarta. |
| [getSidName(int sid)](#getSidName-int-) | Hämtar namn för den angivna SID. |
| [gidToUnicode(GlyphId gid)](#gidToUnicode-com.aspose.font.GlyphId-) | Avkodar Gid till Unicode. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [unicodeToGid(long unicode)](#unicodeToGid-long-) | Avkodar en unicode och returnerar glyph id. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### decodeToGid(long charCode) {#decodeToGid-long-}
```
public GlyphId decodeToGid(long charCode)
```


Hämtar Gid för angiven charCode. Denna metod är avsedd för CFF CIDFonts, där charCode måste vara ett giltigt CID‑värde. Glyph‑id är ett unikt nummer för en glyf, vilket är beroende av \\_font‑typen. CFF‑fontens glyf‑id kan vara en instans av klassen ( GlyphStringId ) eller klassen ( GlyphUInt32Id ).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| charCode | long | Teckenkod (CID) för att hämta glyfid. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to CID passed.
### decodeToGidParameterized(IEncodingParameters parameters, long charCode) {#decodeToGidParameterized-com.aspose.font.IEncodingParameters-long-}
```
public GlyphId decodeToGidParameterized(IEncodingParameters parameters, long charCode)
```


Parametriserad avkodningsmetod. Stöds inte för CFF‑fonttyp.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| parameters | [IEncodingParameters](../../com.aspose.font/iencodingparameters) | Implementering av IEncodingParameters-gränssnittet. |
| charCode | long | Teckenkod för att hämta glyph‑identifierare för. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to charCode passed.
### encode(long gid, long charCode) {#encode-long-long-}
```
public void encode(long gid, long charCode)
```


Kodar glyfen. Stöds inte för CFF‑fonttyper.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| gid | long | Glyfid |
| charCode | long | CharCode associerad med glyfid. |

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
### getNameToCharCodeIndex() {#getNameToCharCodeIndex--}
```
public NameToCodeMap getNameToCharCodeIndex()
```


Returnerar namn‑till‑teckenkod‑kodningskarta. Obs: teckenkod är inte Unicode. Teckenkod är ett teckenindex i fontens kodningstabell \"table\".

**Returns:**
[NameToCodeMap](../../com.aspose.font/nametocodemap) - Name to character code encoding map.
### getNameToGidIndex() {#getNameToGidIndex--}
```
public NameToCodeMap getNameToGidIndex()
```


Returnerar namn‑till‑teckenkod‑kodningskarta. Obs: teckenkod är inte Unicode. Teckenkod är ett teckenindex i fontens kodningstabell \"table\".

**Returns:**
[NameToCodeMap](../../com.aspose.font/nametocodemap) - Name to character code encoding map.
### getNameToSidIndex() {#getNameToSidIndex--}
```
public NameToCodeMap getNameToSidIndex()
```


Returnerar namn‑till‑teckenkod‑kodningskarta. Obs: teckenkod är inte Unicode. Teckenkod är ett teckenindex i fontens kodningstabell \"table\".

**Returns:**
[NameToCodeMap](../../com.aspose.font/nametocodemap) - Name to character code encoding map.
### getSidName(int sid) {#getSidName-int-}
```
public String getSidName(int sid)
```


Hämtar namn för den angivna SID.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sid | int | Strängidentifierare. |

**Returns:**
java.lang.String – Namn från String‑INDEX om hittad.
### gidToUnicode(GlyphId gid) {#gidToUnicode-com.aspose.font.GlyphId-}
```
public long gidToUnicode(GlyphId gid)
```


Avkodar Gid till Unicode. Glyfid är ett unikt nummer för en glyf, vilket är beroende av \\_font‑typen. CFF‑fontens glyfid kan vara en instans av klassen ( GlyphStringId ) eller klassen ( GlyphUInt32Id ).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| gid | [GlyphId](../../com.aspose.font/glyphid) | Glyph‑identifierare för symbolen som ska avkodas. |

**Returns:**
long - Unicode‑värde relaterat till det överförda glyph‑id‑et.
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




### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### unicodeToGid(long unicode) {#unicodeToGid-long-}
```
public GlyphId unicodeToGid(long unicode)
```


Avkodar en Unicode och returnerar glyfid. Glyfid är ett unikt nummer för en glyf, vilket är beroende av \\_font‑typen. CFF‑fontens glyfid kan vara en instans av klassen ( GlyphStringId ) eller klassen ( GlyphUInt32Id ).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | long | Unicode för att få glyph‑identifierare för. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to unicode passed.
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

