---
title: "TtfEncodingParameters"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF kodlama parametrelerini temsil eder."
type: docs
weight: 101
url: /tr/java/com.aspose.font/ttfencodingparameters/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.IEncodingParameters](../../com.aspose.font/iencodingparameters)
```
public class TtfEncodingParameters implements IEncodingParameters
```

TTF kodlama parametrelerini temsil eder. TTF Yazı tipinden belirli bir kodlamayı talep etmek için kullanılmalıdır.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [TtfEncodingParameters(int platformId, int platformSpecificId)](#TtfEncodingParameters-int-int-) | TtfEncodingParameters sınıfının yeni bir örneğini başlatır. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getPlatformId()](#getPlatformId--) | PlatformId değerini al. |
| [getPlatformSpecificId()](#getPlatformSpecificId--) | PlatformSpecificId değerini alır. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setPlatformId(int value)](#setPlatformId-int-) | PlatformId değerini ayarlar. |
| [setPlatformSpecificId(int value)](#setPlatformSpecificId-int-) | PlatformSpecificId değerini ayarlar. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfEncodingParameters(int platformId, int platformSpecificId) {#TtfEncodingParameters-int-int-}
```
public TtfEncodingParameters(int platformId, int platformSpecificId)
```


TtfEncodingParameters sınıfının yeni bir örneğini başlatır. Platform Id ve Platforma özgü kodlama kimliğini parametre olarak alır. Bu parametreler, ana yazı tipi CMap tablosundan özel bir CMap alt tablosu talep etmek için kullanılır; OpenType Font Dosyası spesifikasyonunda 'CMap' ve 'name' tablolarına bakınız.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| platformId | int | Platform kimliği. |
| platformSpecificId | int | Platforma özgü kodlama kimliği. |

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
### getPlatformId() {#getPlatformId--}
```
public int getPlatformId()
```


PlatformId değerini al.

**Returns:**
int - PlatformId değeri.
### getPlatformSpecificId() {#getPlatformSpecificId--}
```
public int getPlatformSpecificId()
```


PlatformSpecificId değerini alır.

**Returns:**
int - PlatformSpecificId değeri.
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




### setPlatformId(int value) {#setPlatformId-int-}
```
public void setPlatformId(int value)
```


PlatformId değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int | PlatformId değeri. |

### setPlatformSpecificId(int value) {#setPlatformSpecificId-int-}
```
public void setPlatformSpecificId(int value)
```


PlatformSpecificId değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int | PlatformSpecificId değeri. |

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

