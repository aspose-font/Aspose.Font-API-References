---
title: "TtfHeadTable"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die Kopf‑Tabelle der TTF‑Font‑Datei dar."
type: docs
weight: 108
url: /de/java/com.aspose.font/ttfheadtable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfHeadTable extends TtfTableBase
```

Stellt die "head"-Tabelle der TTF-Schriftdatei dar.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCheckSumAdjustment()](#getCheckSumAdjustment--) | Liefert uint32 checkSumAdjustment. |
| [getClass()](#getClass--) |  |
| [getCreated()](#getCreated--) | Liefert longDateTime erstelltes internationales Datum. |
| [getFlags()](#getFlags--) | Liefert uint16 flags. |
| [getFontDirectionHint()](#getFontDirectionHint--) | Liefert int16 fontDirectionHint. 0 Gemischte Richtungs‑Glyphs; 1 Nur stark von links nach rechts gerichtete Glyphs; 2 Wie 1, enthält aber auch neutrale; -1 Nur stark von rechts nach links gerichtete Glyphs; -2 Wie -1, enthält aber auch neutrale. |
| [getFontRevision()](#getFontRevision--) | Erhalte die feste fontRevision, die vom Font‑Hersteller festgelegt wurde. |
| [getGlyphDataFormat()](#getGlyphDataFormat--) | Liefert int16 glyphDataFormat 0 für das aktuelle Format. |
| [getIndexToLocFormat()](#getIndexToLocFormat--) | Liefert int16 indexToLocFormat 0 für kurze Offsets, 1 für lange. |
| [getLowestRecPPEM()](#getLowestRecPPEM--) | Liefert uint16 lowestRecPPEM kleinste lesbare Größe in Pixeln. |
| [getMacStyle()](#getMacStyle--) | Liefert uint16 macStyle. |
| [getMagicNumber()](#getMagicNumber--) | Liefert uint32 magicNumber, gesetzt auf 0x5F0F3CF5. |
| [getModified()](#getModified--) | Liefert longDateTime modifiziertes internationales Datum. |
| [getOffset()](#getOffset--) | Ermittelt den Versatz vom Anfang des sfnt. |
| [getTag()](#getTag--) | Gibt den Tabellentag zurück. |
| [getTtfTables()](#getTtfTables--) | Verweis auf das TTF-Tabellen-Repository. |
| [getUnitsPerEM()](#getUnitsPerEM--) | Liefert uint16 unitsPerEM im Bereich von 64 bis 16384. |
| [getVersion()](#getVersion--) | Behoben \_version 0x00010000 falls (\_version 1.0). |
| [getXMax()](#getXMax--) | Liefert FWord xMax für alle Glyphenbegrenzungsrahmen. |
| [getXMin()](#getXMin--) | Liefert FWord xMin für alle Glyphenbegrenzungsrahmen. |
| [getYMax()](#getYMax--) | Liefert FWord yMax für alle Glyphenbegrenzungsrahmen. |
| [getYMin()](#getYMin--) | Liefert FWord yMin für alle Glyphenbegrenzungsrahmen. |
| [hashCode()](#hashCode--) |  |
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
### getCheckSumAdjustment() {#getCheckSumAdjustment--}
```
public long getCheckSumAdjustment()
```


Liefert uint32 checkSumAdjustment. Zur Berechnung: Auf 0 setzen, die Prüfsumme für die 'head'-Tabelle berechnen und im Tabellendirectory eintragen, die gesamte Schrift als uint32 summieren und dann B1B0AFBA - Summe speichern. Die Prüfsumme für die 'head'-Tabelle wird nicht falsch sein. Das ist in Ordnung.

**Returns:**
long - Uint32 checkSumAdjustment.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCreated() {#getCreated--}
```
public Date getCreated()
```


Liefert longDateTime erstelltes internationales Datum.

**Returns:**
java.util.Date - LongDateTime erstelltes internationales Datum.
### getFlags() {#getFlags--}
```
public int getFlags()
```


Liefert uint16 flags.

**Returns:**
int - UInt16 flags.
### getFontDirectionHint() {#getFontDirectionHint--}
```
public short getFontDirectionHint()
```


Liefert int16 fontDirectionHint. 0 Gemischte Richtungs‑Glyphs; 1 Nur stark von links nach rechts gerichtete Glyphs; 2 Wie 1, enthält aber auch neutrale; -1 Nur stark von rechts nach links gerichtete Glyphs; -2 Wie -1, enthält aber auch neutrale.

**Returns:**
short - Int16 fontDirectionHint.
### getFontRevision() {#getFontRevision--}
```
public float getFontRevision()
```


Erhalte die feste fontRevision, die vom Font‑Hersteller festgelegt wurde.

**Returns:**
float - Fixed fontRevision, gesetzt vom Schrifthersteller.
### getGlyphDataFormat() {#getGlyphDataFormat--}
```
public short getGlyphDataFormat()
```


Liefert int16 glyphDataFormat 0 für das aktuelle Format.

**Returns:**
short - Int16 glyphDataFormat 0 für das aktuelle Format.
### getIndexToLocFormat() {#getIndexToLocFormat--}
```
public short getIndexToLocFormat()
```


Liefert int16 indexToLocFormat 0 für kurze Offsets, 1 für lange.

**Returns:**
short - Int16 indexToLocFormat 0 für kurze Offsets, 1 für lange.
### getLowestRecPPEM() {#getLowestRecPPEM--}
```
public int getLowestRecPPEM()
```


Liefert uint16 lowestRecPPEM kleinste lesbare Größe in Pixeln.

**Returns:**
int - UInt16 lowestRecPPEM kleinste lesbare Größe in Pixeln.
### getMacStyle() {#getMacStyle--}
```
public int getMacStyle()
```


Liefert uint16 macStyle.

**Returns:**
int - UInt16 macStyle.
### getMagicNumber() {#getMagicNumber--}
```
public long getMagicNumber()
```


Liefert uint32 magicNumber, gesetzt auf 0x5F0F3CF5.

**Returns:**
long - UInt32 magicNumber, gesetzt auf 0x5F0F3CF5.
### getModified() {#getModified--}
```
public Date getModified()
```


Liefert longDateTime modifiziertes internationales Datum.

**Returns:**
java.util.Date - LongDateTime modifiziertes internationales Datum.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Ermittelt den Versatz vom Anfang des sfnt.

**Returns:**
long - Versatz vom Anfang des sfnt.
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
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


Liefert uint16 unitsPerEM im Bereich von 64 bis 16384.

**Returns:**
long - UInt16 unitsPerEM im Bereich von 64 bis 16384.
### getVersion() {#getVersion--}
```
public float getVersion()
```


Behoben \_version 0x00010000 falls (\_version 1.0).

**Returns:**
float - Festgelegte \_version 0x00010000, wenn (\_version 1.0).
### getXMax() {#getXMax--}
```
public short getXMax()
```


Liefert FWord xMax für alle Glyphenbegrenzungsrahmen.

**Returns:**
kurz - FWord xMax für alle Glyph-Bounding-Boxen.
### getXMin() {#getXMin--}
```
public short getXMin()
```


Liefert FWord xMin für alle Glyphenbegrenzungsrahmen.

**Returns:**
kurz - FWord xMin für alle Glyph-Bounding-Boxen.
### getYMax() {#getYMax--}
```
public short getYMax()
```


Liefert FWord yMax für alle Glyphenbegrenzungsrahmen.

**Returns:**
kurz - FWord yMax für alle Glyph-Bounding-Boxen.
### getYMin() {#getYMin--}
```
public short getYMin()
```


Liefert FWord yMin für alle Glyphenbegrenzungsrahmen.

**Returns:**
kurz - FWord yMin für alle Glyph-Bounding-Boxen.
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

