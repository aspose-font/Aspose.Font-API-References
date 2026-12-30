---
title: "StringIndexDataProvider"
second_title: "Aspose.Font Java için API Referansı"
description: "CFF String INDEX yapısına erişim işlevselliğini bildirir."
type: docs
weight: 83
url: /tr/java/com.aspose.font/stringindexdataprovider/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.ICffIndexDataProvider](../../com.aspose.font/icffindexdataprovider)
```
public abstract class StringIndexDataProvider implements ICffIndexDataProvider
```

CFF String INDEX yapısına erişim işlevselliğini bildirir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [StringIndexDataProvider()](#StringIndexDataProvider--) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [addString(String value)](#addString-java.lang.String-) | CFF String INDEX yapısına dize ekler. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Belirtilen indeksteki dizeyi alır/ayar. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | CFF INDEX yapısındaki nesne sayısı. |
| [getRawBytes()](#getRawBytes--) | CFF INDEX yapısının tüm baytlarını alır. |
| [getString(int index)](#getString-int-) | CFF String INDEX yapısından belirtilen indeksteki dizeyi alır. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeString(int index)](#removeString-int-) | CFF String Index yapısından belirtilen indeksteki dizeyi kaldırır. |
| [set(int index, String value)](#set-int-java.lang.String-) |  |
| [setString(String value, int index)](#setString-java.lang.String-int-) | CFF String Index yapısında belirtilen indeksteki dizeyi ayarlar. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### StringIndexDataProvider() {#StringIndexDataProvider--}
```
public StringIndexDataProvider()
```


### addString(String value) {#addString-java.lang.String-}
```
public abstract void addString(String value)
```


CFF String INDEX yapısına dize ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String | Dize değeri |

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


Belirtilen indeksteki dizeyi alır/ayar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Dize indeksi, indeks CFF INDEX yapısındaki sıralı bir sayı anlamına gelir, SID değildir. |

**Returns:**
java.lang.String - Dize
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


CFF INDEX yapısındaki nesne sayısı.

**Returns:**
int
### getRawBytes() {#getRawBytes--}
```
public abstract byte[] getRawBytes()
```


CFF INDEX yapısının tüm baytlarını alır.

**Returns:**
byte[] - CFF INDEX yapısının baytları
### getString(int index) {#getString-int-}
```
public abstract String getString(int index)
```


CFF String INDEX yapısından belirtilen indeksteki dizeyi alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Dize indeksi, indeks CFF INDEX yapısındaki sıralı bir sayı anlamına gelir, SID değildir. |

**Returns:**
java.lang.String - Dize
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




### removeString(int index) {#removeString-int-}
```
public abstract void removeString(int index)
```


CFF String Index yapısından belirtilen indeksteki dizeyi kaldırır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Dize indeksi, indeks CFF INDEX yapısındaki sıralı bir sayı anlamına gelir, SID değildir. |

### set(int index, String value) {#set-int-java.lang.String-}
```
public abstract void set(int index, String value)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int |  |
| değer | java.lang.String |  |

### setString(String value, int index) {#setString-java.lang.String-int-}
```
public abstract void setString(String value, int index)
```


CFF String Index yapısında belirtilen indeksteki dizeyi ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String | Dize değeri |
| indeks | int | Dize indeksi, indeks CFF INDEX yapısındaki sıralı bir sayı anlamına gelir, SID değildir. |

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

