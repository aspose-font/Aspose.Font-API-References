---
title: "AxisRecord"
second_title: "Aspose.Font Java için API Referansı"
description: "Axis Record yapısını temsil eder."
type: docs
weight: 10
url: /tr/java/com.aspose.font/axisrecord/
---
**Inheritance:**
java.lang.Object
```
public class AxisRecord
```

Axis Record yapısını temsil eder. Spec: eksen kaydı tek bir tasarım ekseni hakkında bilgi sağlar.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [AxisRecord(String tag, int axisNameId, int axisOrdering)](#AxisRecord-java.lang.String-int-int-) | Yapıcı |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAxisNameId()](#getAxisNameId--) | axisNameID alanını döndürür. |
| [getAxisOrdering()](#getAxisOrdering--) | axisOrdering alanını döndürür. |
| [getClass()](#getClass--) |  |
| [getTag()](#getTag--) | tasarım varyasyonu eksenini tanımlayan bir tag döndürür. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AxisRecord(String tag, int axisNameId, int axisOrdering) {#AxisRecord-java.lang.String-int-int-}
```
public AxisRecord(String tag, int axisNameId, int axisOrdering)
```


Yapıcı

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tag | java.lang.String | Tag, spec: tasarım varyasyonu eksenini tanımlayan bir tag |
| axisNameId | int | Bu eksen için görüntüleme dizesi sağlayan 'name' tablosundaki girişlerin ad kimliği |
| axisOrdering | int | Uygulamaların yüz adı sıralamasını belirlemek veya aile ya da yüz adları oluştururken etiketlerin sırasını belirlemek için kullanabileceği değer. |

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
### getAxisNameId() {#getAxisNameId--}
```
public int getAxisNameId()
```


axisNameID alanını döndürür. Spec: axisNameID alanı, uygulama kullanıcı arayüzlerinde ekseni referans göstermek için 'name' tablosundan dizeler elde etmek amacıyla kullanılabilecek bir ad kimliği sağlar.

**Returns:**
int - axisNameID alanı.
### getAxisOrdering() {#getAxisOrdering--}
```
public int getAxisOrdering()
```


axisOrdering alanını döndürür. Spec: Uygulamaların yüz adı sıralamasını belirlemek veya aile ya da yüz adları oluştururken etiketlerin sırasını belirlemek için kullanabileceği bir değer.

**Returns:**
int - axisOrdering alanı.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getTag() {#getTag--}
```
public String getTag()
```


tasarım varyasyonu eksenini tanımlayan bir tag döndürür. Spec: Her eksen kaydı, ekseni belirten bir tag içerir. Tag değerleri, OpenType Design-Variation Axis Tag Registry'de açıklanan eksen tag kurallarına uymalıdır.

**Returns:**
java.lang.String - tasarım varyasyonu eksenini tanımlayan bir tag.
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

