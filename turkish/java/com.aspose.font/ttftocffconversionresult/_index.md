---
title: "TtfToCffConversionResult"
second_title: "Aspose.Font Java için API Referansı"
description: "TrueType yazı tipini CFF formatına dönüştürmenin sonucunu temsil eder."
type: docs
weight: 122
url: /tr/java/com.aspose.font/ttftocffconversionresult/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontConversionResult](../../com.aspose.font/fontconversionresult)
```
public class TtfToCffConversionResult extends FontConversionResult
```

TrueType yazı tipini CFF formatına dönüştürmenin sonucunu temsil eder.

Dönüştürülmüş CFF yazı tipini ve TrueType'den CFF'ye dönüşümüne özgü ek bilgileri içerir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCodeToCidMap()](#getCodeToCidMap--) | Kaynak TrueType yazı tipinin karakter kodları ile dönüştürülmüş CID‑anahtarlı CFF yazı tipinin CID'leri arasında bir eşleme alır. |
| [getFont()](#getFont--) | Dönüştürme işlemi tarafından üretilen yazı tipini alır. |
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
### getCodeToCidMap() {#getCodeToCidMap--}
```
public Map<Long,Long> getCodeToCidMap()
```


Kaynak TrueType yazı tipinin karakter kodları ile dönüştürülmüş CID‑anahtarlı CFF yazı tipinin CID'leri arasında bir eşleme alır.

Yazı tipi CID‑anahtarlı CFF yazı tipine dönüştürüldüğünde eşleme kullanılabilir.

**Returns:**
java.util.Map<java.lang.Long,java.lang.Long>
### getFont() {#getFont--}
```
public Font getFont()
```


Dönüştürme işlemi tarafından üretilen yazı tipini alır.

**Returns:**
[Font](../../com.aspose.font/font)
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

