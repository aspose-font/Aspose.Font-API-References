---
title: "TtfLtshTable"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF Yazı Tipi dosyasının Doğrusal Eşik tablosunu temsil eder."
type: docs
weight: 112
url: /tr/java/com.aspose.font/ttfltshtable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfLtshTable extends TtfTableBase
```

TTF Yazı Tipi dosyasının Doğrusal Eşik tablosunu temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getNumGlyphs()](#getNumGlyphs--) | Glif sayısını alır ("numGlyphs" 'maxp' tablosundan). |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
| [getVersion()](#getVersion--) | Tablonun \_versiyonunu alır. |
| [getYPel(int glyphNum)](#getYPel-int-) | Glif numarası yanlışsa glif/zero için dikey pel yüksekliğini döndürür. |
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
### getNumGlyphs() {#getNumGlyphs--}
```
public int getNumGlyphs()
```


Glif sayısını alır ("numGlyphs" 'maxp' tablosundan).

**Returns:**
int - Glif sayısı ("numGlyphs" 'maxp' tablosundan).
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
### getVersion() {#getVersion--}
```
public int getVersion()
```


Tablonun \_versiyonunu alır.

**Returns:**
int - Tablo \_version.
### getYPel(int glyphNum) {#getYPel-int-}
```
public byte getYPel(int glyphNum)
```


Glif numarası yanlışsa glif/zero için dikey pel yüksekliğini döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphNum | int | Bir glif numarası (indeks). |

**Returns:**
byte - Glif için dikey piksel yüksekliği / glif numarası yanlışsa sıfır.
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

