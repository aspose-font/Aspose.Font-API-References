---
title: "TtfPostTable"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die post‑Tabelle der TTF‑Schriftdatei dar."
type: docs
weight: 116
url: /de/java/com.aspose.font/ttfposttable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfPostTable extends TtfTableBase
```

Stellt die "post"-Tabelle der TTF-Schriftdatei dar
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllGlyphIndexesForGlyphName(String glyphName)](#getAllGlyphIndexesForGlyphName-java.lang.String-) | Liefert ein Array von Glyphen‑Indizes nach Glyphen‑Name. |
| [getClass()](#getClass--) |  |
| [getFormat()](#getFormat--) | Liefert das feste Format (\_version) dieser Tabelle. |
| [getGlyphIndex(String glyphName)](#getGlyphIndex-java.lang.String-) | Liefert den Glyphen‑Index nach Glyphen‑Name. |
| [getGlyphName(long glyphIndex)](#getGlyphName-long-) | Liefert den Glyphen‑Namen nach Glyphen‑Index. |
| [getItalicAngle()](#getItalicAngle--) | Liefert den festen italicAngle – Kursivwinkel in Grad. |
| [getMaxMemType1()](#getMaxMemType1--) | Liefert uint32 maxMemType1 – maximalen Speicherverbrauch, wenn eine TrueType‑Schrift als Type‑1‑Schrift heruntergeladen wird. |
| [getMaxMemType42()](#getMaxMemType42--) | Liefert uint32 maxMemType42 – maximalen Speicherverbrauch, wenn eine TrueType‑Schrift als Type‑42‑Schrift heruntergeladen wird. |
| [getMinMemType1()](#getMinMemType1--) | Liefert uint32 minMemType1 – minimalen Speicherverbrauch, wenn eine TrueType‑Schrift als Type‑1‑Schrift heruntergeladen wird. |
| [getMinMemType42()](#getMinMemType42--) | Liefert uint32 minMemType42 – minimalen Speicherverbrauch, wenn eine TrueType‑Schrift als Type‑42‑Schrift heruntergeladen wird. |
| [getOffset()](#getOffset--) | Ermittelt den Versatz vom Anfang des sfnt. |
| [getTableFormat()](#getTableFormat--) | Liefert das feste Format (\_version) dieser Tabelle. |
| [getTag()](#getTag--) | Gibt den Tabellentag zurück. |
| [getTtfTables()](#getTtfTables--) | Verweis auf das TTF-Tabellen-Repository. |
| [getUnderlinePosition()](#getUnderlinePosition--) | Liefert FWord underlinePosition – Unterstreichungsposition. |
| [getUnderlineThickness()](#getUnderlineThickness--) | Liefert FWord underlineThickness – Unterstreichungsstärke. |
| [hasNoPostScriptNames()](#hasNoPostScriptNames--) | Gibt an, dass keine PostScript‑Namensinformationen für die Glyphen in dieser Schriftdatei bereitgestellt werden. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | Liefert uint32 isFixedPitch. 0, wenn die Schrift proportional ist, ungleich 0, wenn die Schrift nicht proportional ist (d. h. monospaced). |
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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAllGlyphIndexesForGlyphName(String glyphName) {#getAllGlyphIndexesForGlyphName-java.lang.String-}
```
public long[] getAllGlyphIndexesForGlyphName(String glyphName)
```


Liefert ein Array von Glyphen‑Indizes nach Glyphen‑Name.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphName | java.lang.String | Glyphen‑Name |

**Returns:**
long[] - Array von Glyphen‑Indizes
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


Liefert das feste Format (\_version) dieser Tabelle.

**Returns:**
float - Festes Format (\_version) dieser Tabelle.
### getGlyphIndex(String glyphName) {#getGlyphIndex-java.lang.String-}
```
public long getGlyphIndex(String glyphName)
```


Liefert den Glyphen‑Index nach Glyphen‑Name.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphName | java.lang.String | Glyph‑Name. |

**Returns:**
long - Glyphen‑Index. Wenn keine PostScript‑Namensinformationen für die Glyphen in dieser Schriftdatei bereitgestellt werden, wird der Index 0 zurückgegeben, der das undefinierte Glyphen‑Symbol oder das ".notdef"‑Glyph darstellt.
### getGlyphName(long glyphIndex) {#getGlyphName-long-}
```
public String getGlyphName(long glyphIndex)
```


Liefert den Glyphen‑Namen nach Glyphen‑Index.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphIndex | long | Glyph‑Index. |

**Returns:**
java.lang.String - Glyphen‑Name. Wenn keine PostScript‑Namensinformationen für die Glyphen in dieser Schriftdatei bereitgestellt werden, wird null zurückgegeben.
### getItalicAngle() {#getItalicAngle--}
```
public float getItalicAngle()
```


Liefert den festen italicAngle – Kursivwinkel in Grad.

**Returns:**
float - Festes italicAngle – Kursivwinkel in Grad.
### getMaxMemType1() {#getMaxMemType1--}
```
public long getMaxMemType1()
```


Liefert uint32 maxMemType1 – maximalen Speicherverbrauch, wenn eine TrueType‑Schrift als Type‑1‑Schrift heruntergeladen wird.

**Returns:**
long - UInt32 maxMemType1 Maximale Speichernutzung, wenn ein TrueType‑Font als Type‑1‑Font heruntergeladen wird.
### getMaxMemType42() {#getMaxMemType42--}
```
public long getMaxMemType42()
```


Liefert uint32 maxMemType42 – maximalen Speicherverbrauch, wenn eine TrueType‑Schrift als Type‑42‑Schrift heruntergeladen wird.

**Returns:**
long - UInt32 maxMemType42 Maximale Speichernutzung, wenn ein TrueType‑Font als Type‑42‑Font heruntergeladen wird.
### getMinMemType1() {#getMinMemType1--}
```
public long getMinMemType1()
```


Liefert uint32 minMemType1 – minimalen Speicherverbrauch, wenn eine TrueType‑Schrift als Type‑1‑Schrift heruntergeladen wird.

**Returns:**
long - UInt32 minMemType1 Minimale Speichernutzung, wenn ein TrueType‑Font als Type‑1‑Font heruntergeladen wird.
### getMinMemType42() {#getMinMemType42--}
```
public long getMinMemType42()
```


Liefert uint32 minMemType42 – minimalen Speicherverbrauch, wenn eine TrueType‑Schrift als Type‑42‑Schrift heruntergeladen wird.

**Returns:**
long - UInt32 minMemType42 Minimale Speichernutzung, wenn ein TrueType‑Font als Type‑42‑Font heruntergeladen wird.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Ermittelt den Versatz vom Anfang des sfnt.

**Returns:**
long - Versatz vom Anfang des sfnt.
### getTableFormat() {#getTableFormat--}
```
public Version16Dot16 getTableFormat()
```


Liest das feste Format (\_version) dieser Tabelle. Verwenden Sie die Eigenschaften MajorNumber und MinorNUmber des Objekts Version16Dot16 in hexadezimaler Schreibweise, um die verwendete \_version zu erkennen.

**Returns:**
[Version16Dot16](../../com.aspose.font/version16dot16) - Fixed format (\_version) of this table.
### getTag() {#getTag--}
```
public static String getTag()
```


Gibt den Tabellentag zurück.

**Returns:**
java.lang.String - Tabellentag.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Verweis auf das TTF-Tabellen-Repository.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getUnderlinePosition() {#getUnderlinePosition--}
```
public short getUnderlinePosition()
```


Liefert FWord underlinePosition – Unterstreichungsposition.

**Returns:**
short - FWord underlinePosition Unterstreichungsposition.
### getUnderlineThickness() {#getUnderlineThickness--}
```
public short getUnderlineThickness()
```


Liefert FWord underlineThickness – Unterstreichungsstärke.

**Returns:**
short - FWord underlineThickness Unterstreichungsstärke.
### hasNoPostScriptNames() {#hasNoPostScriptNames--}
```
public boolean hasNoPostScriptNames()
```


Gibt an, dass keine PostScript‑Namensinformationen für die Glyphen in dieser Schriftdatei bereitgestellt werden.

**Returns:**
boolean - True, wenn keine PostScript‑Namensinformationen für die Glyphen in dieser Font‑Datei bereitgestellt werden. False, andernfalls.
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


Liefert uint32 isFixedPitch. 0, wenn die Schrift proportional ist, ungleich 0, wenn die Schrift nicht proportional ist (d. h. monospaced).

**Returns:**
long - UInt32 isFixedPitch. 0, wenn der Font proportional proportioniert ist, ungleich 0, wenn der Font nicht proportional proportioniert ist (d. h. monospaced).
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

