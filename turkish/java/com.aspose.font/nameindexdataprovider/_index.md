---
title: "NameIndexDataProvider"
second_title: "Aspose.Font Java için API Referansı"
description: "CFF yazı tipleri için ortak ayarları sağlar."
type: docs
weight: 71
url: /tr/java/com.aspose.font/nameindexdataprovider/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.ICffIndexDataProvider](../../com.aspose.font/icffindexdataprovider)
```
public abstract class NameIndexDataProvider implements ICffIndexDataProvider
```

CFF yazı tipleri için ortak ayarları sağlar.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [NameIndexDataProvider()](#NameIndexDataProvider--) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [addName(String name)](#addName-java.lang.String-) | Bir yazı tipi adını Name INDEX yapısına ekler. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Belirtilen indeksteki yazı tipi adını alır. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | CFF INDEX yapısındaki nesne sayısını alır. |
| [getName(int index)](#getName-int-) | Belirtilen indeksteki yazı tipinin adını alır. |
| [getRawBytes()](#getRawBytes--) | CFF INDEX yapısının tüm baytlarını alır. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeName(int index)](#removeName-int-) | Belirtilen indeksteki adı kaldırır. |
| [set(int index, String name)](#set-int-java.lang.String-) | Belirtilen indeksteki yazı tipi adını belirtir. |
| [setName(String name, int index)](#setName-java.lang.String-int-) | Belirtilen indeksteki yazı tipi adını ayarlar. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### NameIndexDataProvider() {#NameIndexDataProvider--}
```
public NameIndexDataProvider()
```


### addName(String name) {#addName-java.lang.String-}
```
public abstract void addName(String name)
```


Bir yazı tipi adını Name INDEX yapısına ekler. Bu yöntemi dikkatli kullanın çünkü CFF Name INDEX yapısındaki her yazı tipi adı, CFF spesifikasyonuna göre Top DICT indeksindeki karşılık gelen bir DICT yapısına sahip olmalıdır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | java.lang.String |  |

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
### get(int index) {#get-int-}
```
public abstract String get(int index)
```


Belirtilen indeksteki yazı tipi adını alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Yazı tipi indeksi. |

**Returns:**
java.lang.String - Font adı.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCount() {#getCount--}
```
public abstract int getCount()
```


CFF INDEX yapısındaki nesne sayısını alır.

**Returns:**
int
### getName(int index) {#getName-int-}
```
public abstract String getName(int index)
```


Belirtilen indeksteki yazı tipinin adını alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Yazı tipi indeksi. |

**Returns:**
java.lang.String - Yazı tipi adı.
### getRawBytes() {#getRawBytes--}
```
public abstract byte[] getRawBytes()
```


CFF INDEX yapısının tüm baytlarını alır.

**Returns:**
byte[] - CFF INDEX yapısının baytları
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




### removeName(int index) {#removeName-int-}
```
public abstract void removeName(int index)
```


Belirtilen indeksteki adı kaldırır. Bu yöntemi dikkatli kullanın çünkü CFF Name INDEX yapısındaki her yazı tipi adı, CFF spesifikasyonuna göre Top DICT indeksindeki karşılık gelen bir DICT yapısına sahip olmalıdır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Yazı tipi indeksi. |

### set(int index, String name) {#set-int-java.lang.String-}
```
public abstract void set(int index, String name)
```


Belirtilen indeksteki yazı tipi adını belirtir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Yazı tipi indeksi. |
| ad | java.lang.String | Yazı tipi adı. |

### setName(String name, int index) {#setName-java.lang.String-int-}
```
public abstract void setName(String name, int index)
```


Belirtilen indeksteki yazı tipi adını ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | java.lang.String | Yazı tipi adı. |
| indeks | int | Yazı tipi indeksi. |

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

