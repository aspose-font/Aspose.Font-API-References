---
title: "TtfMaxpTable"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die maxp‑Tabelle der TTF‑Font‑Datei dar."
type: docs
weight: 113
url: /de/java/com.aspose.font/ttfmaxptable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfMaxpTable extends TtfTableBase
```

Stellt die "maxp"-Tabelle der TTF-Schriftdatei dar
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMaxComponentContours()](#getMaxComponentContours--) | Ermittelt uint16 maxComponentContours Konturen im zusammengesetzten Glyph. |
| [getMaxComponentDepth()](#getMaxComponentDepth--) | Ermittelt uint16 maxComponentDepth Rekursionsebenen, auf 0 gesetzt, wenn die Font nur einfache Glyphen hat. |
| [getMaxComponentElements()](#getMaxComponentElements--) | Ermittelt uint16 maxComponentElements Anzahl der Glyphen, die auf oberster Ebene referenziert werden. |
| [getMaxComponentPoints()](#getMaxComponentPoints--) | Ermittelt uint16 maxComponentPoints Punkte im zusammengesetzten Glyph. |
| [getMaxContours()](#getMaxContours--) | Ermittelt uint16 maxContours Konturen im nicht‑zusammengesetzten Glyph. |
| [getMaxFunctionDefs()](#getMaxFunctionDefs--) | Ermittelt uint16 maxFunctionDefs Anzahl der FDEFs. |
| [getMaxInstructionDefs()](#getMaxInstructionDefs--) | Ermittelt uint16 maxInstructionDefs Anzahl der IDEFs. |
| [getMaxPoints()](#getMaxPoints--) | Ermittelt uint16 maxPoints Punkte im nicht‑zusammengesetzten Glyph. |
| [getMaxSizeOfInstructions()](#getMaxSizeOfInstructions--) | Ermittelt uint16 maxSizeOfInstructions Byteanzahl für Glyph‑Anweisungen. |
| [getMaxStackElements()](#getMaxStackElements--) | Ermittelt uint16 maxStackElements maximale Stapeltiefe. |
| [getMaxStorage()](#getMaxStorage--) | Ermittelt uint16 maxStorage Anzahl der Speicherbereichs‑Positionen. |
| [getMaxTwilightPoints()](#getMaxTwilightPoints--) | Ermittelt uint16 maxTwilightPoints Punkte, die in der Twilight Zone (Z0) verwendet werden. |
| [getMaxZones()](#getMaxZones--) | Ermittelt uint16 maxZones, festgelegt auf 2. |
| [getNumGlyphs()](#getNumGlyphs--) | Ermittelt uint16 numGlyphs die Anzahl der Glyphen in der Font. |
| [getOffset()](#getOffset--) | Ermittelt den Versatz vom Anfang des sfnt. |
| [getTableVersion()](#getTableVersion--) | Ermittelt Format \_version. |
| [getTag()](#getTag--) | Gibt den Tabellentag zurück. |
| [getTtfTables()](#getTtfTables--) | Verweis auf das TTF-Tabellen-Repository. |
| [getVersion()](#getVersion--) | Gibt die feste \_version 0x00010000 zurück, wenn (\_version 1.0). |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getMaxComponentContours() {#getMaxComponentContours--}
```
public int getMaxComponentContours()
```


Ermittelt uint16 maxComponentContours Konturen im zusammengesetzten Glyph.

**Returns:**
int - UInt16 maxComponentContours Konturen im zusammengesetzten Glyph.
### getMaxComponentDepth() {#getMaxComponentDepth--}
```
public int getMaxComponentDepth()
```


Ermittelt uint16 maxComponentDepth Rekursionsebenen, auf 0 gesetzt, wenn die Font nur einfache Glyphen hat.

**Returns:**
int - Uint16 maxComponentDepth Rekursionsebenen, auf 0 setzen, wenn die Schrift nur einfache Glyphen enthält.
### getMaxComponentElements() {#getMaxComponentElements--}
```
public int getMaxComponentElements()
```


Ermittelt uint16 maxComponentElements Anzahl der Glyphen, die auf oberster Ebene referenziert werden.

**Returns:**
int - UInt16 maxComponentElements Anzahl der Glyphen, die auf oberster Ebene referenziert werden.
### getMaxComponentPoints() {#getMaxComponentPoints--}
```
public int getMaxComponentPoints()
```


Ermittelt uint16 maxComponentPoints Punkte im zusammengesetzten Glyph.

**Returns:**
int - UInt16 maxComponentPoints Punkte im zusammengesetzten Glyph.
### getMaxContours() {#getMaxContours--}
```
public int getMaxContours()
```


Ermittelt uint16 maxContours Konturen im nicht‑zusammengesetzten Glyph.

**Returns:**
int - UInt16 maxContours Konturen im nicht zusammengesetzten Glyph.
### getMaxFunctionDefs() {#getMaxFunctionDefs--}
```
public int getMaxFunctionDefs()
```


Ermittelt uint16 maxFunctionDefs Anzahl der FDEFs.

**Returns:**
int - UInt16 maxFunctionDefs Anzahl der FDEFs.
### getMaxInstructionDefs() {#getMaxInstructionDefs--}
```
public int getMaxInstructionDefs()
```


Ermittelt uint16 maxInstructionDefs Anzahl der IDEFs.

**Returns:**
int - UInt16 maxInstructionDefs Anzahl der IDEFs.
### getMaxPoints() {#getMaxPoints--}
```
public int getMaxPoints()
```


Ermittelt uint16 maxPoints Punkte im nicht‑zusammengesetzten Glyph.

**Returns:**
int - UInt16 maxPoints Punkte im nicht zusammengesetzten Glyph.
### getMaxSizeOfInstructions() {#getMaxSizeOfInstructions--}
```
public int getMaxSizeOfInstructions()
```


Ermittelt uint16 maxSizeOfInstructions Byteanzahl für Glyph‑Anweisungen.

**Returns:**
int - UInt16 maxSizeOfInstructions Byteanzahl für Glyph-Anweisungen.
### getMaxStackElements() {#getMaxStackElements--}
```
public int getMaxStackElements()
```


Ermittelt uint16 maxStackElements maximale Stapeltiefe.

**Returns:**
int - UInt16 maxStackElements maximale Stapeltiefe.
### getMaxStorage() {#getMaxStorage--}
```
public int getMaxStorage()
```


Ermittelt uint16 maxStorage Anzahl der Speicherbereichs‑Positionen.

**Returns:**
int - UInt16 maxStorage Anzahl der Speicherbereichspositionen.
### getMaxTwilightPoints() {#getMaxTwilightPoints--}
```
public int getMaxTwilightPoints()
```


Ermittelt uint16 maxTwilightPoints Punkte, die in der Twilight Zone (Z0) verwendet werden.

**Returns:**
int - UInt16 maxTwilightPoints Punkte, die in der Twilight Zone (Z0) verwendet werden.
### getMaxZones() {#getMaxZones--}
```
public int getMaxZones()
```


Ermittelt uint16 maxZones, festgelegt auf 2.

**Returns:**
int - Uint16 maxZones auf 2 gesetzt.
### getNumGlyphs() {#getNumGlyphs--}
```
public int getNumGlyphs()
```


Ermittelt uint16 numGlyphs die Anzahl der Glyphen in der Font.

**Returns:**
int - UInt16 numGlyphs die Anzahl der Glyphen in der Schrift.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Ermittelt den Versatz vom Anfang des sfnt.

**Returns:**
long - Versatz vom Anfang des sfnt.
### getTableVersion() {#getTableVersion--}
```
public Version16Dot16 getTableVersion()
```


Gibt das Format \_version zurück. Verwenden Sie die Eigenschaften MajorNumber und MinorNUmber des Objekts Version16Dot16 in hexadezimaler Notation, um die verwendete \_version zu erkennen.

**Returns:**
[Version16Dot16](../../com.aspose.font/version16dot16) - Format \_version.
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
### getVersion() {#getVersion--}
```
public float getVersion()
```


Gibt die feste \_version 0x00010000 zurück, wenn (\_version 1.0). Veraltet, verwenden Sie stattdessen die Eigenschaft TableVersion.

**Returns:**
float - Festgelegte \_version 0x00010000, wenn (\_version 1.0).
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

