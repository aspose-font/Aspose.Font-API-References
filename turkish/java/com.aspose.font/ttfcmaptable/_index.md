---
title: "TtfCMapTable"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF Yazı Tipi dosyasının cmap tablosunu temsil eder."
type: docs
weight: 97
url: /tr/java/com.aspose.font/ttfcmaptable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfCMapTable extends TtfTableBase
```

TTF Yazı Tipi dosyasının "cmap" tablosunu temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [findUnicodeTable()](#findUnicodeTable--) | Unicode CMap'i arar ve döndürür. |
| [getAllSubtables()](#getAllSubtables--) | CMap tablosundan tüm \_subtables'i döndürür. |
| [getClass()](#getClass--) |  |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getPlatformTables(int platformId, int platformSpecificId)](#getPlatformTables-int-int-) | platformId ve platformSpecificId için CMap \_subtables'i döndürür. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### findUnicodeTable() {#findUnicodeTable--}
```
public TtfCMapFormatBaseTable findUnicodeTable()
```


Unicode CMap'i arar ve döndürür. ucs-4 CMap varsa önce onu döndürür; aksi takdirde bulabildiği herhangi bir unicode cmap'i döndürür.

**Returns:**
[TtfCMapFormatBaseTable](../../com.aspose.font/ttfcmapformatbasetable) - Unicode subtable.
### getAllSubtables() {#getAllSubtables--}
```
public TtfCMapTable.TtfCMapSubtableDescription[] getAllSubtables()
```


CMap tablosundan tüm \_subtables'i döndürür.

**Returns:**
com.aspose.font.TtfCMapTable.TtfCMapSubtableDescription[] - TtfCmapSubtableDescription nesnelerinin dizisi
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


sfnt'nin başlangıcından ofseti alır.

**Returns:**
long - sfnt'nin başlangıcından ofset.
### getPlatformTables(int platformId, int platformSpecificId) {#getPlatformTables-int-int-}
```
public TtfCMapFormatBaseTable[] getPlatformTables(int platformId, int platformSpecificId)
```


platformId ve platformSpecificId için CMap \_subtables'i döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| platformId | int | Platform Kimliği. |
| platformSpecificId | int | Platforma özgü kodlama Kimliği. |

**Returns:**
com.aspose.font.TtfCMapFormatBaseTable[] - CMap \_subtables.
### getTag() {#getTag--}
```
public static String getTag()
```


Tablo etiketini alır.

**Returns:**
java.lang.String - Tablo etiketi.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


TTF tablo deposuna referans.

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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

