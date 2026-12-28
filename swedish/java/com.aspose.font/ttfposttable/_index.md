---
title: "TtfPostTable"
second_title: "Aspose.Font för Java API-referens"
description: "Representerar post‑tabellen i TTF‑teckensnittsfilen"
type: docs
weight: 116
url: /sv/java/com.aspose.font/ttfposttable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfPostTable extends TtfTableBase
```

Representerar "post"-tabellen i TTF-typsnittsfilen
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllGlyphIndexesForGlyphName(String glyphName)](#getAllGlyphIndexesForGlyphName-java.lang.String-) | Hämtar array av glyfindex efter glyfnamn |
| [getClass()](#getClass--) |  |
| [getFormat()](#getFormat--) | Hämtar fast format(\_version) för denna tabell. |
| [getGlyphIndex(String glyphName)](#getGlyphIndex-java.lang.String-) | Hämtar glyfindex efter glyfnamn. |
| [getGlyphName(long glyphIndex)](#getGlyphName-long-) | Hämtar glyfnamn efter glyfindex. |
| [getItalicAngle()](#getItalicAngle--) | Hämtar fast italicAngle (kursiv vinkel i grader). |
| [getMaxMemType1()](#getMaxMemType1--) | Hämtar uint32 maxMemType1 maximal minnesanvändning när ett TrueType‑teckensnitt laddas ner som ett Type 1‑teckensnitt. |
| [getMaxMemType42()](#getMaxMemType42--) | Hämtar uint32 maxMemType42 maximal minnesanvändning när ett TrueType‑teckensnitt laddas ner som ett Type 42‑teckensnitt. |
| [getMinMemType1()](#getMinMemType1--) | Hämtar uint32 minMemType1 minimal minnesanvändning när ett TrueType‑teckensnitt laddas ner som ett Type 1‑teckensnitt. |
| [getMinMemType42()](#getMinMemType42--) | Hämtar uint32 minMemType42 minimal minnesanvändning när ett TrueType‑teckensnitt laddas ner som ett Type 42‑teckensnitt. |
| [getOffset()](#getOffset--) | Hämtar förskjutning från början av sfnt. |
| [getTableFormat()](#getTableFormat--) | Hämtar fast format (\_version) för denna tabell. |
| [getTag()](#getTag--) | Hämtar tabelltagg. |
| [getTtfTables()](#getTtfTables--) | Referens till TTF-tabellens lagringsplats. |
| [getUnderlinePosition()](#getUnderlinePosition--) | Hämtar FWord underlinePosition (understrykningsposition). |
| [getUnderlineThickness()](#getUnderlineThickness--) | Hämtar FWord underlineThickness (understrykningsbredd). |
| [hasNoPostScriptNames()](#hasNoPostScriptNames--) | Indikerar att ingen PostScript‑namninformation tillhandahålls för glyferna i denna teckensnittfil. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | Hämtar uint32 isFixedPitch. 0 om teckensnittet har proportionell avstånd, icke‑noll om teckensnittet inte har proportionell avstånd (dvs. monospaced). |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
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
### getAllGlyphIndexesForGlyphName(String glyphName) {#getAllGlyphIndexesForGlyphName-java.lang.String-}
```
public long[] getAllGlyphIndexesForGlyphName(String glyphName)
```


Hämtar array av glyfindex efter glyfnamn

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphName | java.lang.String | Glyfnamn |

**Returns:**
long[] - array av glyfindex
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFormat() {#getFormat--}
```
public float getFormat()
```


Hämtar fast format(\_version) för denna tabell.

**Returns:**
float - Fast format(\_version) för denna tabell.
### getGlyphIndex(String glyphName) {#getGlyphIndex-java.lang.String-}
```
public long getGlyphIndex(String glyphName)
```


Hämtar glyfindex efter glyfnamn.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphName | java.lang.String | Glyfnamn. |

**Returns:**
long - Glyfindex. När ingen PostScript‑namninformation tillhandahålls för glyferna i denna teckensnittfil, returneras index 0, vilket är den odefinierade glyfen eller ".notdef"‑glyfen.
### getGlyphName(long glyphIndex) {#getGlyphName-long-}
```
public String getGlyphName(long glyphIndex)
```


Hämtar glyfnamn efter glyfindex.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphIndex | long | Glyfindex. |

**Returns:**
java.lang.String - Glyfnamn. När ingen PostScript‑namninformation tillhandahålls för glyferna i denna teckensnittfil, returneras null.
### getItalicAngle() {#getItalicAngle--}
```
public float getItalicAngle()
```


Hämtar fast italicAngle (kursiv vinkel i grader).

**Returns:**
float - Fast italicAngle (kursiv vinkel i grader).
### getMaxMemType1() {#getMaxMemType1--}
```
public long getMaxMemType1()
```


Hämtar uint32 maxMemType1 maximal minnesanvändning när ett TrueType‑teckensnitt laddas ner som ett Type 1‑teckensnitt.

**Returns:**
long - UInt32 maxMemType1 Maximalt minnesanvändning när ett TrueType-typsnitt laddas ner som ett Type 1-typsnitt.
### getMaxMemType42() {#getMaxMemType42--}
```
public long getMaxMemType42()
```


Hämtar uint32 maxMemType42 maximal minnesanvändning när ett TrueType‑teckensnitt laddas ner som ett Type 42‑teckensnitt.

**Returns:**
long - UInt32 maxMemType42 Maximalt minnesanvändning när ett TrueType-typsnitt laddas ner som ett Type 42-typsnitt.
### getMinMemType1() {#getMinMemType1--}
```
public long getMinMemType1()
```


Hämtar uint32 minMemType1 minimal minnesanvändning när ett TrueType‑teckensnitt laddas ner som ett Type 1‑teckensnitt.

**Returns:**
long - UInt32 minMemType1 Minimalt minnesanvändning när ett TrueType-typsnitt laddas ner som ett Type 1-typsnitt.
### getMinMemType42() {#getMinMemType42--}
```
public long getMinMemType42()
```


Hämtar uint32 minMemType42 minimal minnesanvändning när ett TrueType‑teckensnitt laddas ner som ett Type 42‑teckensnitt.

**Returns:**
long - UInt32 minMemType42 Minimalt minnesanvändning när ett TrueType-typsnitt laddas ner som ett Type 42-typsnitt.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Hämtar förskjutning från början av sfnt.

**Returns:**
long - Förskjutning från början av sfnt.
### getTableFormat() {#getTableFormat--}
```
public Version16Dot16 getTableFormat()
```


Hämtar fast format (\_version) för denna tabell. Använd egenskaperna MajorNumber och MinorNUmber för objektet Version16Dot16 i hexadecimal notation för att upptäcka vilken \_version som används.

**Returns:**
[Version16Dot16](../../com.aspose.font/version16dot16) - Fixed format (\_version) of this table.
### getTag() {#getTag--}
```
public static String getTag()
```


Hämtar tabelltagg.

**Returns:**
java.lang.String - Tabelltagg.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Referens till TTF-tabellens lagringsplats.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getUnderlinePosition() {#getUnderlinePosition--}
```
public short getUnderlinePosition()
```


Hämtar FWord underlinePosition (understrykningsposition).

**Returns:**
short - FWord underlinePosition Underlinjeposition.
### getUnderlineThickness() {#getUnderlineThickness--}
```
public short getUnderlineThickness()
```


Hämtar FWord underlineThickness (understrykningsbredd).

**Returns:**
short - FWord underlineThickness Underlinjetjocklek.
### hasNoPostScriptNames() {#hasNoPostScriptNames--}
```
public boolean hasNoPostScriptNames()
```


Indikerar att ingen PostScript‑namninformation tillhandahålls för glyferna i denna teckensnittfil.

**Returns:**
boolean - True, om ingen PostScript-namninformation tillhandahålls för glyferna i denna teckensnittsfil. False, annars.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFixedPitch() {#isFixedPitch--}
```
public long isFixedPitch()
```


Hämtar uint32 isFixedPitch. 0 om teckensnittet har proportionell avstånd, icke‑noll om teckensnittet inte har proportionell avstånd (dvs. monospaced).

**Returns:**
long - UInt32 isFixedPitch. 0 om teckensnittet har proportionell teckenbredd, icke‑noll om teckensnittet inte har proportionell teckenbredd (dvs. monospaced).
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

