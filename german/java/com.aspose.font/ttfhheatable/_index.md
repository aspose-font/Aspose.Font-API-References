---
title: "TtfHheaTable"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die hhea-Tabelle der TTF-Schriftdatei dar."
type: docs
weight: 109
url: /de/java/com.aspose.font/ttfhheatable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfHheaTable extends TtfTableBase
```

Stellt die "hhea"-Tabelle der TTF-Schriftdatei dar.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdvanceWidthMax()](#getAdvanceWidthMax--) | Liest uFWord advanceWidthMax, muss mit den horizontalen Metriken konsistent sein. |
| [getAscent()](#getAscent--) | Liest den Aufstieg. |
| [getCaretOffset()](#getCaretOffset--) | Liest den Offset des Carets. |
| [getCaretSlopeRise()](#getCaretSlopeRise--) | Liest den Anstieg des Caret‑Schiefwinkels. |
| [getCaretSlopeRun()](#getCaretSlopeRun--) | Liest die Laufweite des Caret‑Schiefwinkels. |
| [getClass()](#getClass--) |  |
| [getDescent()](#getDescent--) | Liest den Abstieg. |
| [getLineGap()](#getLineGap--) | Liest die Zeilenlücke. |
| [getMetricDataFormat()](#getMetricDataFormat--) | Liest das Format der Metrikdaten. |
| [getMinLeftSideBearing()](#getMinLeftSideBearing--) | Liest den Wert von MinLeftSideBearing. |
| [getMinRightSideBearing()](#getMinRightSideBearing--) | Liest den Wert von MinRightSideBearing. |
| [getNumOfLongHorMetrics()](#getNumOfLongHorMetrics--) | Liest uint16 numOfLongHorMetrics, Anzahl der Vorschubbreiten in der Metriktabelle. |
| [getOffset()](#getOffset--) | Ermittelt den Versatz vom Anfang des sfnt. |
| [getTag()](#getTag--) | Gibt den Tabellentag zurück. |
| [getTtfTables()](#getTtfTables--) | Verweis auf das TTF-Tabellen-Repository. |
| [getVersion()](#getVersion--) | Liest \_version. |
| [getXMaxExtent()](#getXMaxExtent--) | Liest den Wert von XMaxExtent. |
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
### getAdvanceWidthMax() {#getAdvanceWidthMax--}
```
public int getAdvanceWidthMax()
```


Liest uFWord advanceWidthMax, muss mit den horizontalen Metriken konsistent sein.

**Returns:**
int - uFWord advanceWidthMax muss mit den horizontalen Metriken konsistent sein.
### getAscent() {#getAscent--}
```
public short getAscent()
```


Liest den Aufstieg.

**Returns:**
short - Der Aufstieg.
### getCaretOffset() {#getCaretOffset--}
```
public short getCaretOffset()
```


Liest den Offset des Carets.

**Returns:**
short - Der Offset des Carets.
### getCaretSlopeRise() {#getCaretSlopeRise--}
```
public short getCaretSlopeRise()
```


Liest den Anstieg des Caret‑Schiefwinkels.

**Returns:**
short - Der Anstieg des Caret‑Schiefwinkels.
### getCaretSlopeRun() {#getCaretSlopeRun--}
```
public short getCaretSlopeRun()
```


Liest die Laufweite des Caret‑Schiefwinkels.

**Returns:**
short - Die Laufweite des Caret‑Schiefwinkels.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDescent() {#getDescent--}
```
public short getDescent()
```


Liest den Abstieg.

**Returns:**
short - Der Abstieg.
### getLineGap() {#getLineGap--}
```
public short getLineGap()
```


Liest die Zeilenlücke.

**Returns:**
short - Der Zeilenabstand.
### getMetricDataFormat() {#getMetricDataFormat--}
```
public short getMetricDataFormat()
```


Liest das Format der Metrikdaten.

**Returns:**
short - Das Format der Metrikdaten.
### getMinLeftSideBearing() {#getMinLeftSideBearing--}
```
public short getMinLeftSideBearing()
```


Liest den Wert von MinLeftSideBearing.

**Returns:**
short - Der MinLeftSideBearing-Wert.
### getMinRightSideBearing() {#getMinRightSideBearing--}
```
public short getMinRightSideBearing()
```


Liest den Wert von MinRightSideBearing.

**Returns:**
short - Der MinRightSideBearing-Wert.
### getNumOfLongHorMetrics() {#getNumOfLongHorMetrics--}
```
public int getNumOfLongHorMetrics()
```


Liest uint16 numOfLongHorMetrics, Anzahl der Vorschubbreiten in der Metriktabelle.

**Returns:**
int - UInt16 numOfLongHorMetrics Anzahl der Vorwärtsbreiten in der Metriktabelle.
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
### getVersion() {#getVersion--}
```
public float getVersion()
```


Liest \_version.

**Returns:**
float - Tabellenformat \_version.
### getXMaxExtent() {#getXMaxExtent--}
```
public short getXMaxExtent()
```


Liest den Wert von XMaxExtent.

**Returns:**
short - Der XMaxExtent-Wert.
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

