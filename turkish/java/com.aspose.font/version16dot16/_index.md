---
title: "Version16Dot16"
second_title: "Aspose.Font Java için API Referansı"
description: "Version16Dot16 veri tipini temsil eder"
type: docs
weight: 129
url: /tr/java/com.aspose.font/version16dot16/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Cloneable
```
public class Version16Dot16 implements Cloneable
```

Version16Dot16 veri tipini temsil eder
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Version16Dot16()](#Version16Dot16--) | Yapıcı |
| [Version16Dot16(int majorNumber, int minorNumber)](#Version16Dot16-int-int-) | Yapıcı |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [clone()](#clone--) | Version16Dot16 nesnesinin bir kopyasını oluştur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMajorNumber()](#getMajorNumber--) | Büyük \_version numarasını alır. |
| [getMinorNumber()](#getMinorNumber--) | Küçük \_version numarasını alır. |
| [getRawBytes()](#getRawBytes--) | Version16Dot16 \_version numarası için tüm ham bitleri, 4 bayt boyutunda bir byte dizisi olarak alır. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setMajorNumber(int value)](#setMajorNumber-int-) | Büyük \_version numarasını ayarlar. |
| [setMinorNumber(int value)](#setMinorNumber-int-) | Küçük \_version numarasını ayarlar. |
| [toString()](#toString--) | \_version değerini biçimlendirilmiş bir string olarak döndürür. Örneğin "0.5", "1.1", "3.0" vb. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Version16Dot16() {#Version16Dot16--}
```
public Version16Dot16()
```


Yapıcı

### Version16Dot16(int majorNumber, int minorNumber) {#Version16Dot16-int-int-}
```
public Version16Dot16(int majorNumber, int minorNumber)
```


Yapıcı

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| majorNumber | int | Büyük \_version numarası |
| minorNumber | int | Küçük \_version numarası |

### clone() {#clone--}
```
public Object clone()
```


Version16Dot16 nesnesinin bir kopyasını oluştur.

**Returns:**
java.lang.Object - Version16Dot16 tipinde nesne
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
### getMajorNumber() {#getMajorNumber--}
```
public int getMajorNumber()
```


Büyük \_version numarasını alır. Değer yalnızca onaltılık gösterimde anlamlıdır, örneğin gerçek font dosyalarında 'maxp' için \_version 0.5 4 bayttır: \{0, 0, 80, 0\}, bu da onaltılık temsili 0x00005000 olan bir değerdir. Bu \_version değeri font dosyasından okunduktan sonra, Version16Dot16 nesnesi için Büyük ve küçük numaralar sırasıyla 0 ve 20480 olacaktır. Ve bu değerlerin onaltılık biçimi 0x0000 ve 0x5000'dir.

**Returns:**
int - Büyük \_version numarası.
### getMinorNumber() {#getMinorNumber--}
```
public int getMinorNumber()
```


Küçük \_version numarasını alır. Değer yalnızca onaltılık gösterimde anlamlıdır, örneğin gerçek font dosyalarında 'maxp' için \_version 0.5 4 bayttır: \{0, 0, 80, 0\}, bu da onaltılık temsili 0x00005000 olan bir değerdir. Bu \_version değeri font dosyasından okunduktan sonra, Version16Dot16 nesnesi için Büyük ve küçük numaralar sırasıyla 0 ve 20480 olacaktır. Ve bu değerlerin onaltılık biçimi 0x0000 ve 0x5000'dir.

**Returns:**
int - Küçük \_version numarası.
### getRawBytes() {#getRawBytes--}
```
public byte[] getRawBytes()
```


Version16Dot16 \_version numarası için tüm ham bitleri, 4 bayt boyutunda bir byte dizisi olarak alır.

**Returns:**
byte[] - Version16Dot16 \_version numarası için tüm ham bitler, 4 bayt boyutunda bayt dizisi olarak.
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




### setMajorNumber(int value) {#setMajorNumber-int-}
```
public void setMajorNumber(int value)
```


Büyük \_version numarasını ayarlar. Değer yalnızca onaltılık gösterimde anlamlıdır, örneğin gerçek font dosyalarında 'maxp' için \_version 0.5 4 bayttır: \{0, 0, 80, 0\}, bu da onaltılık temsili 0x00005000 olan bir değerdir. Bu \_version değeri font dosyasından okunduktan sonra, Version16Dot16 nesnesi için Büyük ve küçük numaralar sırasıyla 0 ve 20480 olacaktır. Ve bu değerlerin onaltılık biçimi 0x0000 ve 0x5000'dir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int | Büyük \_version numarası. |

### setMinorNumber(int value) {#setMinorNumber-int-}
```
public void setMinorNumber(int value)
```


Küçük \_version numarasını ayarlar. Değer yalnızca onaltılık gösterimde anlamlıdır, örneğin gerçek font dosyalarında 'maxp' için \_version 0.5 4 bayttır: \{0, 0, 80, 0\}, bu da onaltılık temsili 0x00005000 olan bir değerdir. Bu \_version değeri font dosyasından okunduktan sonra, Version16Dot16 nesnesi için Büyük ve küçük numaralar sırasıyla 0 ve 20480 olacaktır. Ve bu değerlerin onaltılık biçimi 0x0000 ve 0x5000'dir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int | Küçük \_version numarası. |

### toString() {#toString--}
```
public String toString()
```


\_version değerini biçimlendirilmiş bir string olarak döndürür. Örneğin "0.5", "1.1", "3.0" vb.

**Returns:**
java.lang.String - String tipinde nesne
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

