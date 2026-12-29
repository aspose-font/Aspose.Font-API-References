---
title: "TtfStatTable"
second_title: "Aspose.Font für Java API‑Referenz"
description: 
type: docs
weight: 118
url: /de/java/com.aspose.font/ttfstattable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfStatTable extends TtfTableBase
```
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [addAxisRecord(AxisRecord axisRecord)](#addAxisRecord-com.aspose.font.AxisRecord-) | Fügt der Tabelle eine Axis‑Record‑Struktur hinzu. |
| [addAxisValueTable(AxisValueTableBase axisValueTable)](#addAxisValueTable-com.aspose.font.AxisValueTableBase-) | Fügt der Tabelle eine Axis‑Value‑Table‑Struktur hinzu. |
| [clearAxisRecords()](#clearAxisRecords--) | Entfernt alle Achsen‑Records aus der Tabelle. |
| [clearAxisValueTables()](#clearAxisValueTables--) | Entfernt alle Achsen‑Value‑Tables aus der Tabelle. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAxisRecords()](#getAxisRecords--) | Gibt das Array der Design‑Achsen zurück. |
| [getAxisValueCount()](#getAxisValueCount--) | Gibt die Anzahl der Achsen‑Value‑Tables zurück. |
| [getAxisValueTables()](#getAxisValueTables--) | Gibt ein Array von Axis‑Value‑Tables zurück. |
| [getClass()](#getClass--) |  |
| [getDesignAxisCount()](#getDesignAxisCount--) | Gibt die Anzahl der Achsen‑Records zurück. |
| [getElidedFallbackName()](#getElidedFallbackName--) | Spec: Name, der als Rückfall verwendet wird, wenn die Projektion von Namen in ein bestimmtes Schriftmodell einen Unterfamiliennamen erzeugt, der nur entbehrliche Elemente enthält. |
| [getElidedFallbackNameId()](#getElidedFallbackNameId--) | Spec: Namens‑ID, die als Rückfall verwendet wird, wenn die Projektion von Namen in ein bestimmtes Schriftmodell einen Unterfamiliennamen erzeugt, der nur entbehrliche Elemente enthält. |
| [getOffset()](#getOffset--) | Ermittelt den Versatz vom Anfang des sfnt. |
| [getTag()](#getTag--) | Gibt den Tabellentag zurück. |
| [getTtfTables()](#getTtfTables--) | Verweis auf das TTF-Tabellen-Repository. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### addAxisRecord(AxisRecord axisRecord) {#addAxisRecord-com.aspose.font.AxisRecord-}
```
public void addAxisRecord(AxisRecord axisRecord)
```


Fügt der Tabelle eine Axis‑Record‑Struktur hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| axisRecord | [AxisRecord](../../com.aspose.font/axisrecord) | AxisRecord‑Struktur |

### addAxisValueTable(AxisValueTableBase axisValueTable) {#addAxisValueTable-com.aspose.font.AxisValueTableBase-}
```
public void addAxisValueTable(AxisValueTableBase axisValueTable)
```


Fügt der Tabelle eine Axis‑Value‑Table‑Struktur hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| axisValueTable | [AxisValueTableBase](../../com.aspose.font/axisvaluetablebase) | Axis‑Value‑Table‑Struktur |

### clearAxisRecords() {#clearAxisRecords--}
```
public void clearAxisRecords()
```


Entfernt alle Achsen‑Records aus der Tabelle.

### clearAxisValueTables() {#clearAxisValueTables--}
```
public void clearAxisValueTables()
```


Entfernt alle Achsen‑Value‑Tables aus der Tabelle.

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
### getAxisRecords() {#getAxisRecords--}
```
public AxisRecord[] getAxisRecords()
```


Gibt das Array der Design‑Achsen zurück. Das Achsen‑Array ist ein Array von Strukturen des Typs Axis Record. Spec: Der Axis‑Record liefert Informationen über eine einzelne Design‑Achse.

**Returns:**
com.aspose.font.AxisRecord[] – Das Design‑Achsen‑Array.
### getAxisValueCount() {#getAxisValueCount--}
```
public int getAxisValueCount()
```


Gibt die Anzahl der Achsen‑Value‑Tables zurück.

**Returns:**
int – Die Anzahl der Achsen‑Value‑Tables.
### getAxisValueTables() {#getAxisValueTables--}
```
public AxisValueTableBase[] getAxisValueTables()
```


Gibt ein Array von Axis‑Value‑Tables zurück. Spec: Axis‑Value‑Tables liefern Details zu einem bestimmten Stil‑Attributwert auf einer bestimmten Achse der Design‑Variation oder einer Kombination von Design‑Variations‑Achsenwerten sowie die Beziehung dieser Werte zu Bezeichnungen, die als Elemente in Unterfamiliennamen verwendet werden.

**Returns:**
com.aspose.font.AxisValueTableBase[] – Das Array der Axis‑Value‑Tables.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDesignAxisCount() {#getDesignAxisCount--}
```
public int getDesignAxisCount()
```


Gibt die Anzahl der Achsen‑Records zurück. Spec: In einer Schrift mit einer 'fvar'-Tabelle muss dieser Wert größer oder gleich dem axisCount‑Wert in der 'fvar'-Tabelle sein. In allen Schriften muss er größer als Null sein, wenn axisValueCount größer als Null ist.

**Returns:**
int – Die Anzahl der Achsen‑Records.
### getElidedFallbackName() {#getElidedFallbackName--}
```
public String getElidedFallbackName()
```


Spec: Name, der als Rückfall verwendet wird, wenn die Projektion von Namen in ein bestimmtes Schriftmodell einen Unterfamiliennamen erzeugt, der nur entbehrliche Elemente enthält.

**Returns:**
java.lang.String - Der Name, der als Rückfall verwendet wird, wenn die Projektion von Namen in ein bestimmtes Schriftmodell einen Subfamiliennamen erzeugt, der nur aus ausblendbaren Elementen besteht.
### getElidedFallbackNameId() {#getElidedFallbackNameId--}
```
public int getElidedFallbackNameId()
```


Spec: Namens‑ID, die als Rückfall verwendet wird, wenn die Projektion von Namen in ein bestimmtes Schriftmodell einen Unterfamiliennamen erzeugt, der nur entbehrliche Elemente enthält.

**Returns:**
int - Die Namens-ID.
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

