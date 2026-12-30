---
title: "FileSystemStreamSource"
second_title: "Aspose.Font Java için API Referansı"
description: "Dosya sistemine dayalı bir akış kaynağını temsil eder."
type: docs
weight: 32
url: /tr/java/com.aspose.font/filesystemstreamsource/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.StreamSource](../../com.aspose.font/streamsource)
```
public class FileSystemStreamSource extends StreamSource
```

Dosya sistemine dayalı bir akış kaynağını temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [FileSystemStreamSource(String fileName)](#FileSystemStreamSource-java.lang.String-) | Yeni bir FileSystemStreamSource nesnesi başlatır. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | FileSystemStreamSource nesnesini kopyalar. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileName()](#getFileName--) | Dosya adını alır. |
| [getFontStream()](#getFontStream--) | Font dosya akışını döndürür. |
| [getOffset()](#getOffset--) | Kaynak içindeki ofseti alır. |
| [hashCode()](#hashCode--) |  |
| [mustCloseAfterUse()](#mustCloseAfterUse--) | Türetilen sınıflar akışın kapanmasını engelleyebilir. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFileName(String value)](#setFileName-java.lang.String-) | Dosya adını ayarlar. |
| [setOffset(long value)](#setOffset-long-) | Kaynak içindeki ofseti ayarlar. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FileSystemStreamSource(String fileName) {#FileSystemStreamSource-java.lang.String-}
```
public FileSystemStreamSource(String fileName)
```


Yeni bir FileSystemStreamSource nesnesi başlatır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileName | java.lang.String | Dosya adı. |

### deepClone() {#deepClone--}
```
public Object deepClone()
```


FileSystemStreamSource nesnesini kopyalar.

**Returns:**
java.lang.Object - FileSystemStreamSource nesnesinin kopyası.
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
### getFileName() {#getFileName--}
```
public String getFileName()
```


Dosya adını alır.

**Returns:**
java.lang.String - Dosya adı.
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




### setFileName(String value) {#setFileName-java.lang.String-}
```
public void setFileName(String value)
```


Dosya adını ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String | Dosya adı. |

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

