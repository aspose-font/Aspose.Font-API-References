---
title: "TtfStatTable"
second_title: "Aspose.Font Java için API Referansı"
description: 
type: docs
weight: 118
url: /tr/java/com.aspose.font/ttfstattable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfStatTable extends TtfTableBase
```
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [addAxisRecord(AxisRecord axisRecord)](#addAxisRecord-com.aspose.font.AxisRecord-) | Tabloya bir Axis Record yapısı ekler. |
| [addAxisValueTable(AxisValueTableBase axisValueTable)](#addAxisValueTable-com.aspose.font.AxisValueTableBase-) | Tabloya bir Axis Value Table yapısı ekler. |
| [clearAxisRecords()](#clearAxisRecords--) | Tablodan tüm axis kayıtlarını kaldırır. |
| [clearAxisValueTables()](#clearAxisValueTables--) | Tablodan tüm axis değer tablolarını kaldırır. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAxisRecords()](#getAxisRecords--) | Tasarım eksenleri dizisini döndürür. |
| [getAxisValueCount()](#getAxisValueCount--) | Axis value tablolarının sayısını döndürür. |
| [getAxisValueTables()](#getAxisValueTables--) | Axis Value Table dizisini döndürür. |
| [getClass()](#getClass--) |  |
| [getDesignAxisCount()](#getDesignAxisCount--) | Axis kayıtlarının sayısını döndürür. |
| [getElidedFallbackName()](#getElidedFallbackName--) | Spec: İsim, belirli bir font modeline isimlerin yansıtılması sonucunda yalnızca atılabilir öğeler içeren bir alt aile adı üretilirse yedek olarak kullanılır. |
| [getElidedFallbackNameId()](#getElidedFallbackNameId--) | Spec: İsim kimliği, belirli bir font modeline isimlerin yansıtılması sonucunda yalnızca atılabilir öğeler içeren bir alt aile adı üretilirse yedek olarak kullanılır. |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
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


Tabloya bir Axis Record yapısı ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| axisRecord | [AxisRecord](../../com.aspose.font/axisrecord) | AxisRecord yapısı |

### addAxisValueTable(AxisValueTableBase axisValueTable) {#addAxisValueTable-com.aspose.font.AxisValueTableBase-}
```
public void addAxisValueTable(AxisValueTableBase axisValueTable)
```


Tabloya bir Axis Value Table yapısı ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| axisValueTable | [AxisValueTableBase](../../com.aspose.font/axisvaluetablebase) | Eksen değer tablosu yapısı |

### clearAxisRecords() {#clearAxisRecords--}
```
public void clearAxisRecords()
```


Tablodan tüm axis kayıtlarını kaldırır.

### clearAxisValueTables() {#clearAxisValueTables--}
```
public void clearAxisValueTables()
```


Tablodan tüm axis değer tablolarını kaldırır.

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
### getAxisRecords() {#getAxisRecords--}
```
public AxisRecord[] getAxisRecords()
```


Tasarım eksenleri dizisini döndürür. Eksen dizisi, Axis Record tipinde yapıların dizisidir. Spec: eksen kaydı, tek bir tasarım ekseni hakkında bilgi sağlar.

**Returns:**
com.aspose.font.AxisRecord[] - Tasarım eksenleri dizisi.
### getAxisValueCount() {#getAxisValueCount--}
```
public int getAxisValueCount()
```


Axis value tablolarının sayısını döndürür.

**Returns:**
int - Eksen değer tablolarının sayısı.
### getAxisValueTables() {#getAxisValueTables--}
```
public AxisValueTableBase[] getAxisValueTables()
```


Axis Value Tables dizisini döndürür. Spec: Axis Value Tables, tasarım varyasyonunun belirli bir eksenindeki belirli bir stil-öznitelik değerine ilişkin ayrıntılar veya tasarım-varyasyon eksen değerlerinin bir kombinasyonu ve bu değerlerin alt aile adlarında öğe olarak kullanılan etiketlerle ilişkisini sağlar.

**Returns:**
com.aspose.font.AxisValueTableBase[] - Axis Value Tables dizisi.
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


Eksen kayıtlarının sayısını döndürür. Spec: 'fvar' tablosu içeren bir fontta, bu değer 'fvar' tablosundaki axisCount değerine eşit ya da büyük olmalıdır. Tüm fontlarda, axisValueCount sıfırdan büyükse, bu değer sıfırdan büyük olmalıdır.

**Returns:**
int - Eksen kayıtlarının sayısı.
### getElidedFallbackName() {#getElidedFallbackName--}
```
public String getElidedFallbackName()
```


Spec: İsim, belirli bir font modeline isimlerin yansıtılması sonucunda yalnızca atılabilir öğeler içeren bir alt aile adı üretilirse yedek olarak kullanılır.

**Returns:**
java.lang.String - Belirli bir font modeline isimlerin projeksiyonu yalnızca çıkarılabilir öğeler içeren bir alt aile adı ürettiğinde kullanılan yedek isim.
### getElidedFallbackNameId() {#getElidedFallbackNameId--}
```
public int getElidedFallbackNameId()
```


Spec: İsim kimliği, belirli bir font modeline isimlerin yansıtılması sonucunda yalnızca atılabilir öğeler içeren bir alt aile adı üretilirse yedek olarak kullanılır.

**Returns:**
int - İsim kimliği.
### getOffset() {#getOffset--}
```
public long getOffset()
```


sfnt'nin başlangıcından ofseti alır.

**Returns:**
long - sfnt'nin başlangıcından ofset.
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

