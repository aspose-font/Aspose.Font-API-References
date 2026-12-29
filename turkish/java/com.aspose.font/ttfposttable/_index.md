---
title: "TtfPostTable"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF yazı tipi dosyasının post tablosunu temsil eder."
type: docs
weight: 116
url: /tr/java/com.aspose.font/ttfposttable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfPostTable extends TtfTableBase
```

TTF yazı tipi dosyasının "post" tablosunu temsil eder
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllGlyphIndexesForGlyphName(String glyphName)](#getAllGlyphIndexesForGlyphName-java.lang.String-) | Glif adına göre glif indekslerinin dizisini alır. |
| [getClass()](#getClass--) |  |
| [getFormat()](#getFormat--) | Bu tablonun sabit format (\_version) değerini alır. |
| [getGlyphIndex(String glyphName)](#getGlyphIndex-java.lang.String-) | Glif adına göre glif indeksini alır. |
| [getGlyphName(long glyphIndex)](#getGlyphName-long-) | Glif indeksine göre glif adını alır. |
| [getItalicAngle()](#getItalicAngle--) | Sabit italicAngle değerini alır. İtalik açı derece cinsindendir. |
| [getMaxMemType1()](#getMaxMemType1--) | uint32 maxMemType1 değerini alır. TrueType Yazı Tipi Type 1 Yazı Tipi olarak indirildiğinde maksimum bellek kullanımını gösterir. |
| [getMaxMemType42()](#getMaxMemType42--) | uint32 maxMemType42 değerini alır. TrueType yazı tipi Type 42 yazı tipi olarak indirildiğinde maksimum bellek kullanımını gösterir. |
| [getMinMemType1()](#getMinMemType1--) | uint32 minMemType1 değerini alır. TrueType Yazı Tipi Type 1 Yazı Tipi olarak indirildiğinde minimum bellek kullanımını gösterir. |
| [getMinMemType42()](#getMinMemType42--) | uint32 minMemType42 değerini alır. TrueType yazı tipi Type 42 yazı tipi olarak indirildiğinde minimum bellek kullanımını gösterir. |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getTableFormat()](#getTableFormat--) | Bu tablonun sabit format (\_version) değerini alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
| [getUnderlinePosition()](#getUnderlinePosition--) | FWord underlinePosition değerini alır. Alt çizgi konumu. |
| [getUnderlineThickness()](#getUnderlineThickness--) | FWord underlineThickness değerini alır. Alt çizgi kalınlığı. |
| [hasNoPostScriptNames()](#hasNoPostScriptNames--) | Bu yazı tipi dosyasındaki glifler için PostScript adı bilgisinin sağlanmadığını gösterir. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | uint32 isFixedPitch değerini alır. Yazı tipi orantılı aralıklıysa 0, orantılı aralıklı değilse (yani tek aralıklı) sıfırdan farklı bir değer döner. |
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
### getAllGlyphIndexesForGlyphName(String glyphName) {#getAllGlyphIndexesForGlyphName-java.lang.String-}
```
public long[] getAllGlyphIndexesForGlyphName(String glyphName)
```


Glif adına göre glif indekslerinin dizisini alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphName | java.lang.String | Glif adı |

**Returns:**
long[] - glif indekslerinin dizisi
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFormat() {#getFormat--}
```
public float getFormat()
```


Bu tablonun sabit format (\_version) değerini alır.

**Returns:**
float - Bu tablonun sabit format (\_version) değeri.
### getGlyphIndex(String glyphName) {#getGlyphIndex-java.lang.String-}
```
public long getGlyphIndex(String glyphName)
```


Glif adına göre glif indeksini alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphName | java.lang.String | Glyph adı. |

**Returns:**
long - Glif indeksi. Bu yazı tipi dosyasındaki glifler için PostScript adı bilgisi sağlanmadığında, tanımsız glif veya ".notdef" glifi olan 0 indeksini döndürür.
### getGlyphName(long glyphIndex) {#getGlyphName-long-}
```
public String getGlyphName(long glyphIndex)
```


Glif indeksine göre glif adını alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphIndex | long | Glyph dizini. |

**Returns:**
java.lang.String - Glif adı. Bu yazı tipi dosyasındaki glifler için PostScript adı bilgisi sağlanmadığında, null döndürür.
### getItalicAngle() {#getItalicAngle--}
```
public float getItalicAngle()
```


Sabit italicAngle değerini alır. İtalik açı derece cinsindendir.

**Returns:**
float - Sabit italicAngle değeri. İtalik açı derece cinsindendir.
### getMaxMemType1() {#getMaxMemType1--}
```
public long getMaxMemType1()
```


uint32 maxMemType1 değerini alır. TrueType Yazı Tipi Type 1 Yazı Tipi olarak indirildiğinde maksimum bellek kullanımını gösterir.

**Returns:**
long - UInt32 maxMemType1 TrueType Font bir Type 1 Font olarak indirildiğinde maksimum bellek kullanımı.
### getMaxMemType42() {#getMaxMemType42--}
```
public long getMaxMemType42()
```


uint32 maxMemType42 değerini alır. TrueType yazı tipi Type 42 yazı tipi olarak indirildiğinde maksimum bellek kullanımını gösterir.

**Returns:**
long - UInt32 maxMemType42 TrueType font bir Type 42 Font olarak indirildiğinde maksimum bellek kullanımı.
### getMinMemType1() {#getMinMemType1--}
```
public long getMinMemType1()
```


uint32 minMemType1 değerini alır. TrueType Yazı Tipi Type 1 Yazı Tipi olarak indirildiğinde minimum bellek kullanımını gösterir.

**Returns:**
long - UInt32 minMemType1 TrueType Font bir Type 1 Font olarak indirildiğinde minimum bellek kullanımı.
### getMinMemType42() {#getMinMemType42--}
```
public long getMinMemType42()
```


uint32 minMemType42 değerini alır. TrueType yazı tipi Type 42 yazı tipi olarak indirildiğinde minimum bellek kullanımını gösterir.

**Returns:**
long - UInt32 minMemType42 TrueType font bir Type 42 Font olarak indirildiğinde minimum bellek kullanımı.
### getOffset() {#getOffset--}
```
public long getOffset()
```


sfnt'nin başlangıcından ofseti alır.

**Returns:**
long - sfnt'nin başlangıcından ofset.
### getTableFormat() {#getTableFormat--}
```
public Version16Dot16 getTableFormat()
```


Bu tablonun sabit formatını (\_version) alır. Kullanılan \_version'ı tespit etmek için nesne Version16Dot16'in MajorNumber ve MinorNUmber özelliklerini onaltılık gösterimde kullanın.

**Returns:**
[Version16Dot16](../../com.aspose.font/version16dot16) - Fixed format (\_version) of this table.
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
### getUnderlinePosition() {#getUnderlinePosition--}
```
public short getUnderlinePosition()
```


FWord underlinePosition değerini alır. Alt çizgi konumu.

**Returns:**
short - FWord underlinePosition Alt çizgi konumu.
### getUnderlineThickness() {#getUnderlineThickness--}
```
public short getUnderlineThickness()
```


FWord underlineThickness değerini alır. Alt çizgi kalınlığı.

**Returns:**
short - FWord underlineThickness Alt çizgi kalınlığı.
### hasNoPostScriptNames() {#hasNoPostScriptNames--}
```
public boolean hasNoPostScriptNames()
```


Bu yazı tipi dosyasındaki glifler için PostScript adı bilgisinin sağlanmadığını gösterir.

**Returns:**
boolean - True, eğer bu font dosyasındaki glifler için PostScript adı bilgisi sağlanmamışsa. False, aksi takdirde.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFixedPitch() {#isFixedPitch--}
```
public long isFixedPitch()
```


uint32 isFixedPitch değerini alır. Yazı tipi orantılı aralıklıysa 0, orantılı aralıklı değilse (yani tek aralıklı) sıfırdan farklı bir değer döner.

**Returns:**
long - UInt32 isFixedPitch. Font orantılı aralıklıysa 0, Font orantılı aralıklı değilse (yani tek aralıklı) sıfırdan farklı bir değer.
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

