---
title: "TtfMaxpTable"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF font dosyasının maxp tablosunu temsil eder"
type: docs
weight: 113
url: /tr/java/com.aspose.font/ttfmaxptable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfMaxpTable extends TtfTableBase
```

TTF yazı tipi dosyasının "maxp" tablosunu temsil eder
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMaxComponentContours()](#getMaxComponentContours--) | Bileşik glifte uint16 maxComponentContours konturlarını alır. |
| [getMaxComponentDepth()](#getMaxComponentDepth--) | Font yalnızca basit glifler içeriyorsa 0 olarak ayarlanan, uint16 maxComponentDepth yineleme seviyelerini alır. |
| [getMaxComponentElements()](#getMaxComponentElements--) | Üst seviyede başvurulan glif sayısını gösteren uint16 maxComponentElements değerini alır. |
| [getMaxComponentPoints()](#getMaxComponentPoints--) | Bileşik glifte uint16 maxComponentPoints noktalarını alır. |
| [getMaxContours()](#getMaxContours--) | Bileşik olmayan glifte uint16 maxContours konturlarını alır. |
| [getMaxFunctionDefs()](#getMaxFunctionDefs--) | FDEF sayısını gösteren uint16 maxFunctionDefs değerini alır. |
| [getMaxInstructionDefs()](#getMaxInstructionDefs--) | IDEF sayısını gösteren uint16 maxInstructionDefs değerini alır. |
| [getMaxPoints()](#getMaxPoints--) | Bileşik olmayan glifte uint16 maxPoints noktalarını al. |
| [getMaxSizeOfInstructions()](#getMaxSizeOfInstructions--) | Glif talimatları için byte sayısını gösteren uint16 maxSizeOfInstructions değerini alır. |
| [getMaxStackElements()](#getMaxStackElements--) | Maksimum yığın derinliğini gösteren uint16 maxStackElements değerini alır. |
| [getMaxStorage()](#getMaxStorage--) | Depolama Alanı konumlarının sayısını gösteren uint16 maxStorage değerini alır. |
| [getMaxTwilightPoints()](#getMaxTwilightPoints--) | Twilight Zone (Z0)'da kullanılan uint16 maxTwilightPoints noktalarını alır. |
| [getMaxZones()](#getMaxZones--) | 2 olarak ayarlanan uint16 maxZones değerini alır. |
| [getNumGlyphs()](#getNumGlyphs--) | Font'taki glif sayısını gösteren uint16 numGlyphs değerini alır. |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getTableVersion()](#getTableVersion--) | format \_version'ı alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
| [getVersion()](#getVersion--) | Sabit \_version 0x00010000 değerini alır, eğer (\_version 1.0) ise. |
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


Bileşik glifte uint16 maxComponentContours konturlarını alır.

**Returns:**
int - UInt16 maxComponentContours birleşik glifteki konturlar.
### getMaxComponentDepth() {#getMaxComponentDepth--}
```
public int getMaxComponentDepth()
```


Font yalnızca basit glifler içeriyorsa 0 olarak ayarlanan, uint16 maxComponentDepth yineleme seviyelerini alır.

**Returns:**
int - Uint16 maxComponentDepth özyineleme seviyeleri, yazı tipi yalnızca basit glifler içeriyorsa 0 olarak ayarlanır.
### getMaxComponentElements() {#getMaxComponentElements--}
```
public int getMaxComponentElements()
```


Üst seviyede başvurulan glif sayısını gösteren uint16 maxComponentElements değerini alır.

**Returns:**
int - UInt16 maxComponentElements üst seviyede başvurulan glif sayısı.
### getMaxComponentPoints() {#getMaxComponentPoints--}
```
public int getMaxComponentPoints()
```


Bileşik glifte uint16 maxComponentPoints noktalarını alır.

**Returns:**
int - UInt16 maxComponentPoints birleşik glifteki nokta sayısı.
### getMaxContours() {#getMaxContours--}
```
public int getMaxContours()
```


Bileşik olmayan glifte uint16 maxContours konturlarını alır.

**Returns:**
int - UInt16 maxContours birleşik olmayan glifteki konturlar.
### getMaxFunctionDefs() {#getMaxFunctionDefs--}
```
public int getMaxFunctionDefs()
```


FDEF sayısını gösteren uint16 maxFunctionDefs değerini alır.

**Returns:**
int - UInt16 maxFunctionDefs FDEF sayısı.
### getMaxInstructionDefs() {#getMaxInstructionDefs--}
```
public int getMaxInstructionDefs()
```


IDEF sayısını gösteren uint16 maxInstructionDefs değerini alır.

**Returns:**
int - UInt16 maxInstructionDefs IDEF sayısı.
### getMaxPoints() {#getMaxPoints--}
```
public int getMaxPoints()
```


Bileşik olmayan glifte uint16 maxPoints noktalarını al.

**Returns:**
int - UInt16 maxPoints birleşik olmayan glifteki nokta sayısı.
### getMaxSizeOfInstructions() {#getMaxSizeOfInstructions--}
```
public int getMaxSizeOfInstructions()
```


Glif talimatları için byte sayısını gösteren uint16 maxSizeOfInstructions değerini alır.

**Returns:**
int - UInt16 maxSizeOfInstructions glif talimatları için bayt sayısı.
### getMaxStackElements() {#getMaxStackElements--}
```
public int getMaxStackElements()
```


Maksimum yığın derinliğini gösteren uint16 maxStackElements değerini alır.

**Returns:**
int - UInt16 maxStackElements maksimum yığın derinliği.
### getMaxStorage() {#getMaxStorage--}
```
public int getMaxStorage()
```


Depolama Alanı konumlarının sayısını gösteren uint16 maxStorage değerini alır.

**Returns:**
int - UInt16 maxStorage Depolama Alanı konumlarının sayısı.
### getMaxTwilightPoints() {#getMaxTwilightPoints--}
```
public int getMaxTwilightPoints()
```


Twilight Zone (Z0)'da kullanılan uint16 maxTwilightPoints noktalarını alır.

**Returns:**
int - UInt16 maxTwilightPoints Alacakaranlık Bölgesi (Z0)'de kullanılan noktalar.
### getMaxZones() {#getMaxZones--}
```
public int getMaxZones()
```


2 olarak ayarlanan uint16 maxZones değerini alır.

**Returns:**
int - Uint16 maxZones 2 olarak ayarlanır.
### getNumGlyphs() {#getNumGlyphs--}
```
public int getNumGlyphs()
```


Font'taki glif sayısını gösteren uint16 numGlyphs değerini alır.

**Returns:**
int - UInt16 numGlyphs Yazı tipindeki glif sayısı.
### getOffset() {#getOffset--}
```
public long getOffset()
```


sfnt'nin başlangıcından ofseti alır.

**Returns:**
long - sfnt'nin başlangıcından ofset.
### getTableVersion() {#getTableVersion--}
```
public Version16Dot16 getTableVersion()
```


Format \_version değerini alır. Kullanılan \_version'ı tespit etmek için Version16Dot16 nesnesinin MajorNumber ve MinorNUmber özelliklerini onaltılık gösterimde kullan.

**Returns:**
[Version16Dot16](../../com.aspose.font/version16dot16) - Format \_version.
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
### getVersion() {#getVersion--}
```
public float getVersion()
```


Sabit \_version 0x00010000 değerini alır, eğer (\_version 1.0) ise. Kullanımdan kaldırıldı, bunun yerine TableVersion özelliğini kullan.

**Returns:**
float - Sabit \_version 0x00010000, eğer (\_version 1.0) ise.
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

