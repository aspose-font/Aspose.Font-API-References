---
title: "ByteContentStreamSource"
second_title: "Aspose.Font Java için API Referansı"
description: "_content akışına dayalı bir akış kaynağını temsil eder."
type: docs
weight: 17
url: /tr/java/com.aspose.font/bytecontentstreamsource/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.StreamSource](../../com.aspose.font/streamsource)
```
public class ByteContentStreamSource extends StreamSource
```

\_content akışına dayalı bir akış kaynağını temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [ByteContentStreamSource(byte[] fileContent)](#ByteContentStreamSource-byte---) | Yeni ByteContentStreamSource nesnesini başlatır. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | ByteContentStreamSource nesnesini klonlar. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontStream()](#getFontStream--) | Font dosya akışını döndürür. |
| [getOffset()](#getOffset--) | Kaynak içindeki ofseti alır. |
| [hashCode()](#hashCode--) |  |
| [mustCloseAfterUse()](#mustCloseAfterUse--) | Türetilen sınıflar akışın kapanmasını engelleyebilir. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setOffset(long value)](#setOffset-long-) | Kaynak içindeki ofseti ayarlar. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ByteContentStreamSource(byte[] fileContent) {#ByteContentStreamSource-byte---}
```
public ByteContentStreamSource(byte[] fileContent)
```


Yeni ByteContentStreamSource nesnesini başlatır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileContent | byte[] | Dosya baytları. |

### deepClone() {#deepClone--}
```
public Object deepClone()
```


ByteContentStreamSource nesnesini klonlar.

**Returns:**
java.lang.Object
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
### getFontStream() {#getFontStream--}
```
public InputStream getFontStream()
```


Font dosya akışını döndürür. Kullanımdan sonra akışı kapatmayı unutmayın.

**Returns:**
java.io.InputStream - Font dosya akışı.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Kaynak içindeki ofseti alır.

**Returns:**
long - Kaynak içindeki ofset.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### mustCloseAfterUse() {#mustCloseAfterUse--}
```
public boolean mustCloseAfterUse()
```


Türetilen sınıflar akışın kapanmasını engelleyebilir. Akış kaynağı kullanım sonrası akışın kapatılmasını istiyorsa true döndürür. Aksi takdirde false döndürür.

**Returns:**
boolean - Akış kaynağı kullanım sonrası akışın kapatılmasını istiyorsa true, aksi takdirde false.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setOffset(long value) {#setOffset-long-}
```
public void setOffset(long value)
```


Kaynak içindeki ofseti ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long | Kaynak içindeki ofset. |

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

