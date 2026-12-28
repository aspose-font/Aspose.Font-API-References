---
title: "TtcFontSource"
second_title: "Aspose.Font Java için API Referansı"
description: "TTC Yazı Tipi kaynağını temsil eder."
type: docs
weight: 88
url: /tr/java/com.aspose.font/ttcfontsource/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.font.IFontSource
```
public class TtcFontSource implements IFontSource
```

TTC Yazı Tipi kaynağını temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [TtcFontSource(StreamSource source)](#TtcFontSource-com.aspose.font.StreamSource-) | IStreamSource akışı sağlayan nesneye dayalı olarak TTC Yazı tipi kaynağı oluşturur. |
| [TtcFontSource(String filePath)](#TtcFontSource-java.lang.String-) | ttc yazı tipi koleksiyonu dosya yoluna dayanarak TTC Font kaynağı oluşturur. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontDefinitions()](#getFontDefinitions--) | TTC Font kaynağının Yazı Tipi tanımı dizisini döndürür. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtcFontSource(StreamSource source) {#TtcFontSource-com.aspose.font.StreamSource-}
```
public TtcFontSource(StreamSource source)
```


IStreamSource akışı sağlayan nesneye dayalı olarak TTC Yazı tipi kaynağı oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | TTC Font koleksiyonu verilerini çıkarmak için kaynak akışı. |

### TtcFontSource(String filePath) {#TtcFontSource-java.lang.String-}
```
public TtcFontSource(String filePath)
```


ttc yazı tipi koleksiyonu dosya yoluna dayanarak TTC Font kaynağı oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filePath | java.lang.String | Yazı tipi koleksiyonu dosyası. |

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
### getFontDefinitions() {#getFontDefinitions--}
```
public FontDefinition[] getFontDefinitions()
```


TTC Font kaynağının Yazı Tipi tanımı dizisini döndürür.

**Returns:**
com.aspose.font.FontDefinition[] - TTC Font kaynağından tüm yazı tipi tanımları.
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

