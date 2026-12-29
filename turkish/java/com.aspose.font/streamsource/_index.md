---
title: "StreamSource"
second_title: "Aspose.Font Java için API Referansı"
description: "Gerektiğinde bir dosya akışı elde etmenin bir yolunu tanımlar."
type: docs
weight: 82
url: /tr/java/com.aspose.font/streamsource/
---
**Inheritance:**
java.lang.Object
```
public abstract class StreamSource
```

Gerektiğinde bir dosya akışı elde etmenin bir yolunu tanımlar.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [StreamSource()](#StreamSource--) | Akış kaynağı örneğini başlatır. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Akış kaynağı nesnesini klonlar. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontStream()](#getFontStream--) | Font akışını döndürür. |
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
### StreamSource() {#StreamSource--}
```
public StreamSource()
```


Akış kaynağı örneğini başlatır.

### deepClone() {#deepClone--}
```
public abstract Object deepClone()
```


Akış kaynağı nesnesini klonlar.

**Returns:**
java.lang.Object - Akış kaynağı nesnesinin kopyası.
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
public abstract InputStream getFontStream()
```


Font akışını döndürür.

**Returns:**
java.io.InputStream - Font akışı.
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

