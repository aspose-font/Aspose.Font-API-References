---
title: "TtfCMapTable"
second_title: "Riferimento API di Aspose.Font per Java"
description: "Rappresenta la tabella cmap del file di font TTF."
type: docs
weight: 97
url: /it/java/com.aspose.font/ttfcmaptable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfCMapTable extends TtfTableBase
```

Rappresenta la tabella "cmap" del file font TTF.
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [findUnicodeTable()](#findUnicodeTable--) | Cerca e restituisce la CMap Unicode. |
| [getAllSubtables()](#getAllSubtables--) | Restituisce tutte le \_subtables dalla tabella CMap. |
| [getClass()](#getClass--) |  |
| [getOffset()](#getOffset--) | Ottiene l'offset dall'inizio di sfnt. |
| [getPlatformTables(int platformId, int platformSpecificId)](#getPlatformTables-int-int-) | Restituisce le \_subtables CMap per planformId e platformSpecificId. |
| [getTag()](#getTag--) | Ottiene il tag della tabella. |
| [getTtfTables()](#getTtfTables--) | Riferimento al repository della tabella TTF. |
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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### findUnicodeTable() {#findUnicodeTable--}
```
public TtfCMapFormatBaseTable findUnicodeTable()
```


Cerca e restituisce il CMap Unicode. se c'è un CMap ucs-4 - lo restituisce per primo; altrimenti - restituisce qualsiasi CMap Unicode che riesce a trovare.

**Returns:**
[TtfCMapFormatBaseTable](../../com.aspose.font/ttfcmapformatbasetable) - Unicode subtable.
### getAllSubtables() {#getAllSubtables--}
```
public TtfCMapTable.TtfCMapSubtableDescription[] getAllSubtables()
```


Restituisce tutte le \_subtables dalla tabella CMap.

**Returns:**
com.aspose.font.TtfCMapTable.TtfCMapSubtableDescription[] - array di oggetti TtfCmapSubtableDescription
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


Ottiene l'offset dall'inizio di sfnt.

**Returns:**
long - Offset dall'inizio di sfnt.
### getPlatformTables(int platformId, int platformSpecificId) {#getPlatformTables-int-int-}
```
public TtfCMapFormatBaseTable[] getPlatformTables(int platformId, int platformSpecificId)
```


Restituisce le \_subtables CMap per planformId e platformSpecificId.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| platformId | int | ID piattaforma. |
| platformSpecificId | int | ID codifica specifica della piattaforma. |

**Returns:**
com.aspose.font.TtfCMapFormatBaseTable[] - sottotabelle CMap \_subtables.
### getTag() {#getTag--}
```
public static String getTag()
```


Ottiene il tag della tabella.

**Returns:**
java.lang.String - Tag della tabella.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Riferimento al repository della tabella TTF.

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

