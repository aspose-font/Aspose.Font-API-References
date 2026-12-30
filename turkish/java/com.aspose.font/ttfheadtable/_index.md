---
title: "TtfHeadTable"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF Yazı Tipi dosyasının baş (head) tablosunu temsil eder."
type: docs
weight: 108
url: /tr/java/com.aspose.font/ttfheadtable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfHeadTable extends TtfTableBase
```

TTF Yazı Tipi dosyasının "head" tablosunu temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCheckSumAdjustment()](#getCheckSumAdjustment--) | uint32 checkSumAdjustment değerini alır. |
| [getClass()](#getClass--) |  |
| [getCreated()](#getCreated--) | Oluşturulan uzun tarih zamanını (longDateTime) alır. |
| [getFlags()](#getFlags--) | uint16 bayrakları alır. |
| [getFontDirectionHint()](#getFontDirectionHint--) | int16 fontDirectionHint değerini alır. 0 Karışık yönlü glifler; 1 Yalnızca güçlü şekilde soldan sağa glifler; 2 1 gibi ancak nötrler de içerir; -1 Yalnızca güçlü şekilde sağdan sola glifler; -2 -1 gibi ancak nötrler de içerir. |
| [getFontRevision()](#getFontRevision--) | Yazı tipi üreticisi tarafından ayarlanan sabit fontRevision değerini al. |
| [getGlyphDataFormat()](#getGlyphDataFormat--) | Mevcut format için int16 glyphDataFormat 0 alır. |
| [getIndexToLocFormat()](#getIndexToLocFormat--) | Kısa ofsetler için 0, uzun ofsetler için 1 olan int16 indexToLocFormat alır. |
| [getLowestRecPPEM()](#getLowestRecPPEM--) | Piksel cinsinden en küçük okunabilir boyut olan uint16 lowestRecPPEM alır. |
| [getMacStyle()](#getMacStyle--) | uint16 macStyle alır. |
| [getMagicNumber()](#getMagicNumber--) | 0x5F0F3CF5 olarak ayarlanmış uint32 magicNumber alır. |
| [getModified()](#getModified--) | Değiştirilmiş uluslararası tarih olan longDateTime alır. |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
| [getUnitsPerEM()](#getUnitsPerEM--) | 64 ile 16384 arasında değişen uint16 unitsPerEM alır. |
| [getVersion()](#getVersion--) | \_version 0x00010000 sabitlendi eğer (\_version 1.0). |
| [getXMax()](#getXMax--) | Tüm glif sınırlama kutuları için FWord xMax alır. |
| [getXMin()](#getXMin--) | Tüm glif sınırlama kutuları için FWord xMin alır. |
| [getYMax()](#getYMax--) | Tüm glif sınırlama kutuları için FWord yMax alır. |
| [getYMin()](#getYMin--) | Tüm glif sınırlama kutuları için FWord yMin alır. |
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
### getCheckSumAdjustment() {#getCheckSumAdjustment--}
```
public long getCheckSumAdjustment()
```


uint32 checkSumAdjustment alır. Hesaplamak için: onu 0'a ayarla, 'head' tablosunun sağlama toplamını hesapla ve tablo dizinine koy, tüm fontu uint32 olarak topla, ardından B1B0AFBA - toplamı kaydet. 'head' tablosunun sağlama toplamı yanlış olmayacak. Bu sorun değil.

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


Oluşturulan uzun tarih zamanını (longDateTime) alır.

**Returns:**
java.util.Date - LongDateTime oluşturulan uluslararası tarih.
### getFlags() {#getFlags--}
```
public int getFlags()
```


uint16 bayrakları alır.

**Returns:**
int - UInt16 flags.
### getFontDirectionHint() {#getFontDirectionHint--}
```
public short getFontDirectionHint()
```


int16 fontDirectionHint değerini alır. 0 Karışık yönlü glifler; 1 Yalnızca güçlü şekilde soldan sağa glifler; 2 1 gibi ancak nötrler de içerir; -1 Yalnızca güçlü şekilde sağdan sola glifler; -2 -1 gibi ancak nötrler de içerir.

**Returns:**
short - Int16 fontDirectionHint.
### getFontRevision() {#getFontRevision--}
```
public float getFontRevision()
```


Yazı tipi üreticisi tarafından ayarlanan sabit fontRevision değerini al.

**Returns:**
float - Fixed fontRevision, font üreticisi tarafından ayarlanmış.
### getGlyphDataFormat() {#getGlyphDataFormat--}
```
public short getGlyphDataFormat()
```


Mevcut format için int16 glyphDataFormat 0 alır.

**Returns:**
short - Int16 glyphDataFormat 0, mevcut format için.
### getIndexToLocFormat() {#getIndexToLocFormat--}
```
public short getIndexToLocFormat()
```


Kısa ofsetler için 0, uzun ofsetler için 1 olan int16 indexToLocFormat alır.

**Returns:**
short - Int16 indexToLocFormat 0, kısa ofsetler için, 1 uzun için.
### getLowestRecPPEM() {#getLowestRecPPEM--}
```
public int getLowestRecPPEM()
```


Piksel cinsinden en küçük okunabilir boyut olan uint16 lowestRecPPEM alır.

**Returns:**
int - UInt16 lowestRecPPEM, piksel cinsinden en küçük okunabilir boyut.
### getMacStyle() {#getMacStyle--}
```
public int getMacStyle()
```


uint16 macStyle alır.

**Returns:**
int - UInt16 macStyle.
### getMagicNumber() {#getMagicNumber--}
```
public long getMagicNumber()
```


0x5F0F3CF5 olarak ayarlanmış uint32 magicNumber alır.

**Returns:**
long - UInt32 magicNumber, 0x5F0F3CF5 olarak ayarlanmış.
### getModified() {#getModified--}
```
public Date getModified()
```


Değiştirilmiş uluslararası tarih olan longDateTime alır.

**Returns:**
java.util.Date - LongDateTime değiştirilmiş uluslararası tarih.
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
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


64 ile 16384 arasında değişen uint16 unitsPerEM alır.

**Returns:**
long - UInt16 unitsPerEM, 64 ile 16384 arasında.
### getVersion() {#getVersion--}
```
public float getVersion()
```


\_version 0x00010000 sabitlendi eğer (\_version 1.0).

**Returns:**
float - Sabit \_version 0x00010000, eğer (\_version 1.0) ise.
### getXMax() {#getXMax--}
```
public short getXMax()
```


Tüm glif sınırlama kutuları için FWord xMax alır.

**Returns:**
kısa - FWord xMax tüm glif sınırlama kutuları için.
### getXMin() {#getXMin--}
```
public short getXMin()
```


Tüm glif sınırlama kutuları için FWord xMin alır.

**Returns:**
kısa - FWord xMin tüm glif sınırlama kutuları için.
### getYMax() {#getYMax--}
```
public short getYMax()
```


Tüm glif sınırlama kutuları için FWord yMax alır.

**Returns:**
kısa - FWord yMax tüm glif sınırlama kutuları için.
### getYMin() {#getYMin--}
```
public short getYMin()
```


Tüm glif sınırlama kutuları için FWord yMin alır.

**Returns:**
kısa - FWord yMin tüm glif sınırlama kutuları için.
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

