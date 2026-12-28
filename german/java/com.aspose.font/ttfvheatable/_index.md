---
title: "TtfVheaTable"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die hhea-Tabelle der TTF-Schriftdatei dar."
type: docs
weight: 123
url: /de/java/com.aspose.font/ttfvheatable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfVheaTable extends TtfTableBase
```

Stellt die "hhea"-Tabelle der TTF-Schriftdatei dar.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdvanceHeightMax()](#getAdvanceHeightMax--) | Liefert AdvanceHeightMax. |
| [getAscent()](#getAscent--) | Liefert Ascent. |
| [getCaretOffset()](#getCaretOffset--) | Liefert CaretOffset. |
| [getCaretSlopeRise()](#getCaretSlopeRise--) | Liefert CaretSlopeRise. |
| [getCaretSlopeRun()](#getCaretSlopeRun--) | Liefert CaretSlopeRun. |
| [getClass()](#getClass--) |  |
| [getDescent()](#getDescent--) | Liefert Descent. |
| [getLineGap()](#getLineGap--) | Liefert LineGap. |
| [getMetricDataFormat()](#getMetricDataFormat--) | Liefert MetricDataFormat. |
| [getMinBottomSideBearing()](#getMinBottomSideBearing--) | Liefert MinBottomSideBearing. |
| [getMinTopSideBearing()](#getMinTopSideBearing--) | Liefert MinTopSideBearing. |
| [getNumOfLongVerMetrics()](#getNumOfLongVerMetrics--) | Liefert MetricDataFormat. |
| [getOffset()](#getOffset--) | Ermittelt den Versatz vom Anfang des sfnt. |
| [getTag()](#getTag--) | Gibt den Tabellentag zurück. |
| [getTtfTables()](#getTtfTables--) | Verweis auf das TTF-Tabellen-Repository. |
| [getVersion()](#getVersion--) | Liefert Versionsnummer der vertikalen Header-Tabelle. |
| [getYMaxExtent()](#getYMaxExtent--) | Liefert \_yMaxExtent. |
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
### getAdvanceHeightMax() {#getAdvanceHeightMax--}
```
public short getAdvanceHeightMax()
```


Liefert AdvanceHeightMax. Die maximale Vorwärts-Höhenmessung in FUnits, die in der Schrift gefunden wurde.

**Returns:**
short - Das AdvanceHeightMax.
### getAscent() {#getAscent--}
```
public short getAscent()
```


Liefert Ascent. Abstand in FUnits von der Mittellinie bis zum \_descent der vorherigen Zeile\\u2019s.

**Returns:**
short - Das Ascent.
### getCaretOffset() {#getCaretOffset--}
```
public short getCaretOffset()
```


Liefert CaretOffset.

**Returns:**
short - Das CaretOffset.
### getCaretSlopeRise() {#getCaretSlopeRise--}
```
public short getCaretSlopeRise()
```


Liefert CaretSlopeRise.

**Returns:**
short - Das CaretSlopeRise.
### getCaretSlopeRun() {#getCaretSlopeRun--}
```
public short getCaretSlopeRun()
```


Liefert CaretSlopeRun.

**Returns:**
short - Das CaretSlopeRun.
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


Liefert Descent. Abstand in FUnits von der Mittellinie bis zum \_ascent der nächsten Zeile\\u2019s.

**Returns:**
short - Das Descent.
### getLineGap() {#getLineGap--}
```
public short getLineGap()
```


Liefert LineGap. Der vertikale typografische Abstand für diese Schrift.

**Returns:**
short - Das LineGap.
### getMetricDataFormat() {#getMetricDataFormat--}
```
public short getMetricDataFormat()
```


Liefert MetricDataFormat.

**Returns:**
short - Das MetricDataFormat.
### getMinBottomSideBearing() {#getMinBottomSideBearing--}
```
public short getMinBottomSideBearing()
```


Liefert MinBottomSideBearing. Die minimale untere Seitenrandmessung, die in der Schrift gefunden wurde, in FUnits.

**Returns:**
short - Das MinBottomSideBearing.
### getMinTopSideBearing() {#getMinTopSideBearing--}
```
public short getMinTopSideBearing()
```


Liest MinTopSideBearing. Die minimale obere Seitenrandmessung, die in der Schrift gefunden wurde, in FUnits.

**Returns:**
short - Der MinTopSideBearing.
### getNumOfLongVerMetrics() {#getNumOfLongVerMetrics--}
```
public int getNumOfLongVerMetrics()
```


Liest MetricDataFormat. Anzahl der Vorschubhöhen in der vertikalen Metriktabelle.

**Returns:**
int - Das MetricDataFormat.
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
java.lang.String - Das Tag.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Verweis auf das TTF-Tabellen-Repository.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getVersion() {#getVersion--}
```
public Version16Dot16 getVersion()
```


Liefert Versionsnummer der vertikalen Header-Tabelle.

**Returns:**
[Version16Dot16](../../com.aspose.font/version16dot16) - The Version number of the vertical header table.
### getYMaxExtent() {#getYMaxExtent--}
```
public short getYMaxExtent()
```


Liefert \_yMaxExtent.

**Returns:**
short - Der \_yMaxExtent.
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

