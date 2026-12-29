---
title: "FontFactory"
second_title: "Aspose.Font Java için API Referansı"
description: "Farklı tiplerde fontları açma işlevselliği ve çeşitli nesneler oluşturmak için diğer yöntemleri içerir."
type: docs
weight: 43
url: /tr/java/com.aspose.font/fontfactory/
---
**Inheritance:**
java.lang.Object
```
public class FontFactory
```

Farklı tipteki fontları açma işlevselliğini ve çeşitli nesneler oluşturmak için diğer yöntemleri içerir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [FontFactory()](#FontFactory--) | Yapıcı |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(FontDefinition fontDefinition)](#open-com.aspose.font.FontDefinition-) | FontDefinition nesnesini kullanarak bir yazı tipi açar. |
| [open(FontType fontType, byte[] fontData)](#open-com.aspose.font.FontType-byte---) | Yazı tipini, yazı tipi ve yazı veri bayt dizisi kullanarak açar. |
| [open(FontType fontType, StreamSource fontStreamSource)](#open-com.aspose.font.FontType-com.aspose.font.StreamSource-) | Yazı tipini, yazı tipi ve akış kaynağı kullanarak açar. |
| [open(FontType fontType, String fileName)](#open-com.aspose.font.FontType-java.lang.String-) | Yazı tipini, yazı tipi ve yazı dosyası adı kullanarak açar. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FontFactory() {#FontFactory--}
```
public FontFactory()
```


Yapıcı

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




### open(FontDefinition fontDefinition) {#open-com.aspose.font.FontDefinition-}
```
public Font open(FontDefinition fontDefinition)
```


FontDefinition nesnesini kullanarak bir yazı tipi açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontDefinition | [FontDefinition](../../com.aspose.font/fontdefinition) | Font tanım nesnesi. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, byte[] fontData) {#open-com.aspose.font.FontType-byte---}
```
public Font open(FontType fontType, byte[] fontData)
```


Yazı tipini, yazı tipi ve yazı veri bayt dizisi kullanarak açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Font türü. |
| fontData | byte[] | Fontu yüklemek için bayt dizisi. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, StreamSource fontStreamSource) {#open-com.aspose.font.FontType-com.aspose.font.StreamSource-}
```
public Font open(FontType fontType, StreamSource fontStreamSource)
```


Yazı tipini, yazı tipi ve akış kaynağı kullanarak açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Font türü. |
| fontStreamSource | [StreamSource](../../com.aspose.font/streamsource) | Font için akış kaynağı. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, String fileName) {#open-com.aspose.font.FontType-java.lang.String-}
```
public Font open(FontType fontType, String fileName)
```


Yazı tipini, yazı tipi ve yazı dosyası adı kullanarak açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Font türü. |
| fileName | java.lang.String | Font dosya adı. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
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

