---
title: "TtfVmtxTable"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die vmtx-Tabelle der TTF-Schriftdatei dar."
type: docs
weight: 124
url: /de/java/com.aspose.font/ttfvmtxtable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfVmtxTable extends TtfTableBase
```

Stellt die "vmtx"-Tabelle der TTF-Schriftdatei dar.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getOffset()](#getOffset--) | Ermittelt den Versatz vom Anfang des sfnt. |
| [getTag()](#getTag--) | Gibt den Tabellentag zurück. |
| [getTopSideBearings()](#getTopSideBearings--) | Ermittelt Top Side Bearings. |
| [getTtfTables()](#getTtfTables--) | Verweis auf das TTF-Tabellen-Repository. |
| [getVMetrics()](#getVMetrics--) | Ermittelt vertikale Metriken. |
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
java.lang.String - Das Tabellentag.
### getTopSideBearings() {#getTopSideBearings--}
```
public short[] getTopSideBearings()
```


Ermittelt Top Side Bearings. Array der oberen Seitenabstände des Glyphen.

**Returns:**
short[] - Die Top Side Bearings.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Verweis auf das TTF-Tabellen-Repository.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getVMetrics() {#getVMetrics--}
```
public TtfVmtxTable.LongVerMetric[] getVMetrics()
```


Ermittelt vertikale Metriken.

**Returns:**
com.aspose.font.TtfVmtxTable.LongVerMetric[] - Die vertikalen Metriken.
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

