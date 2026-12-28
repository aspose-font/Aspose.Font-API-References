---
title: "FontFileDefinition"
second_title: "Aspose.Font Java için API Referansı"
description: "Font dosya tanımını temsil eder."
type: docs
weight: 44
url: /tr/java/com.aspose.font/fontfiledefinition/
---
**Inheritance:**
java.lang.Object
```
public class FontFileDefinition
```

Font dosya tanımını temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [FontFileDefinition(StreamSource streamSource)](#FontFileDefinition-com.aspose.font.StreamSource-) | Yalnızca dosya içeriğini kullanarak bir dosya tanımı oluşturur. |
| [FontFileDefinition(String fileExtension, StreamSource streamSource)](#FontFileDefinition-java.lang.String-com.aspose.font.StreamSource-) | Yalnızca dosya içeriğini kullanarak bir dosya tanımı oluşturur. |
| [FontFileDefinition(String fileExtension, StreamSource streamSource, long offset)](#FontFileDefinition-java.lang.String-com.aspose.font.StreamSource-long-) | Yalnızca dosya içeriğini kullanarak bir dosya tanımı oluşturur. |
| [FontFileDefinition(File fontFile)](#FontFileDefinition-java.io.File-) | Font dosyasını (File tarafından temsil edilen) ve dosya içeriğini kullanarak bir dosya tanımı oluşturur. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileExtension()](#getFileExtension--) | Dosya uzantısını alır. |
| [getFileName()](#getFileName--) | Dosya adını alır. |
| [getOffset()](#getOffset--) | Akış içindeki ofseti alır. |
| [getStreamSource()](#getStreamSource--) | Akış kaynağını alır. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FontFileDefinition(StreamSource streamSource) {#FontFileDefinition-com.aspose.font.StreamSource-}
```
public FontFileDefinition(StreamSource streamSource)
```


Yalnızca dosya içeriğini kullanarak bir dosya tanımı oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| streamSource | [StreamSource](../../com.aspose.font/streamsource) | Font akışı kaynağı. |

### FontFileDefinition(String fileExtension, StreamSource streamSource) {#FontFileDefinition-java.lang.String-com.aspose.font.StreamSource-}
```
public FontFileDefinition(String fileExtension, StreamSource streamSource)
```


Yalnızca dosya içeriğini kullanarak bir dosya tanımı oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileExtension | java.lang.String | Yazı tipi dosya uzantısı. |
| streamSource | [StreamSource](../../com.aspose.font/streamsource) | Font akışı kaynağı. |

### FontFileDefinition(String fileExtension, StreamSource streamSource, long offset) {#FontFileDefinition-java.lang.String-com.aspose.font.StreamSource-long-}
```
public FontFileDefinition(String fileExtension, StreamSource streamSource, long offset)
```


Yalnızca dosya içeriğini kullanarak bir dosya tanımı oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileExtension | java.lang.String | Yazı tipi dosya uzantısı. |
| streamSource | [StreamSource](../../com.aspose.font/streamsource) | Font akışı kaynağı. |
| offset | long | Akış kaynağındaki font verisine ofset. |

### FontFileDefinition(File fontFile) {#FontFileDefinition-java.io.File-}
```
public FontFileDefinition(File fontFile)
```


Font dosyasını (File tarafından temsil edilen) ve dosya içeriğini kullanarak bir dosya tanımı oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontFile | java.io.File | File nesnesi. |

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
### getFileExtension() {#getFileExtension--}
```
public String getFileExtension()
```


Dosya uzantısını alır.

**Returns:**
java.lang.String - Dosya uzantısı.
### getFileName() {#getFileName--}
```
public String getFileName()
```


Dosya adını alır.

**Returns:**
java.lang.String - Dosya adı.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Akış içindeki ofseti alır.

**Returns:**
long - Akış içindeki ofset.
### getStreamSource() {#getStreamSource--}
```
public StreamSource getStreamSource()
```


Akış kaynağını alır.

**Returns:**
[StreamSource](../../com.aspose.font/streamsource) - The stream source.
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

