---
title: "CompressionUtils"
second_title: "Aspose.Font Java için API Referansı"
description: "Sıkıştırma ve açma için yardımcı yöntemler sağlar."
type: docs
weight: 28
url: /tr/java/com.aspose.font/compressionutils/
---
**Inheritance:**
java.lang.Object
```
public class CompressionUtils
```

Sıkıştırma ve açma için yardımcı yöntemler sağlar.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [CompressionUtils()](#CompressionUtils--) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [decodeByBrotli(byte[] input)](#decodeByBrotli-byte---) | Verilen Brotli sıkıştırmalı bayt dizisini açar. |
| [encodeByBrotli(byte[] buff, int buffLength)](#encodeByBrotli-byte---int-) | Verilen bayt dizisini Brotli algoritmasıyla sıkıştırır. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CompressionUtils() {#CompressionUtils--}
```
public CompressionUtils()
```


### decodeByBrotli(byte[] input) {#decodeByBrotli-byte---}
```
public static byte[] decodeByBrotli(byte[] input)
```


Verilen Brotli sıkıştırmalı bayt dizisini açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| girdi | byte[] | Sıkıştırılmış veri. |

**Returns:**
byte[] - Açılmış bayt dizisi.
### encodeByBrotli(byte[] buff, int buffLength) {#encodeByBrotli-byte---int-}
```
public static byte[] encodeByBrotli(byte[] buff, int buffLength)
```


Verilen bayt dizisini Brotli algoritmasıyla sıkıştırır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| buff | byte[] | Sıkıştırılacak girdi tamponu. |
| buffLength | int | Sıkıştırılacak verinin uzunluğu. |

**Returns:**
byte[] - Sıkıştırılmış bayt dizisi.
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

