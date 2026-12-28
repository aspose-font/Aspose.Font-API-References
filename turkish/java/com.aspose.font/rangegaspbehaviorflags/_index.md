---
title: "RangeGaspBehaviorFlags"
second_title: "Aspose.Font Java için API Referansı"
description: "İstenen rasterleştirici davranışını tanımlayan bayraklar."
type: docs
weight: 153
url: /tr/java/com.aspose.font/rangegaspbehaviorflags/
---
**Inheritance:**
java.lang.Object, java.lang.Enum
```
public enum RangeGaspBehaviorFlags extends Enum<RangeGaspBehaviorFlags>
```

İstenen rasterleştirici davranışını tanımlayan bayraklar.
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [GASP_DOGRAY](#GASP-DOGRAY) | Gri tonlamalı renderleme kullan (0x0002). |
| [GASP_GRIDFIT](#GASP-GRIDFIT) | Izgara hizalama kullan (0x0001). |
| [GASP_SYMMETRIC_GRIDFIT](#GASP-SYMMETRIC-GRIDFIT) | ClearType simetrik yumuşatma ile ızgara hizalama kullan (0x0004). |
| [GASP_SYMMETRIC_SMOOTHING](#GASP-SYMMETRIC-SMOOTHING) | ClearType® ile çok eksenli yumuşatma kullan (0x0008). |
| [Reserved](#Reserved) | Ayrılmış bayraklar - 0 olarak ayarla (0xfff0). |
| [neither](#neither) | Çok büyük boyutlar için isteğe bağlı, tipik olarak ppem > 2048 (0x0000). |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [<T>valueOf(Class<T> arg0, String arg1)](#-T-valueOf-java.lang.Class-T--java.lang.String-) |  |
| [compareTo(E arg0)](#compareTo-E-) |  |
| [describeConstable()](#describeConstable--) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDeclaringClass()](#getDeclaringClass--) |  |
| [getFlags(int value)](#getFlags-int-) | Bir tamsayı değerine karşılık gelen bayrak kümesini döndürür. |
| [hashCode()](#hashCode--) |  |
| [name()](#name--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [ordinal()](#ordinal--) |  |
| [toInteger(AsFoEnumSet<RangeGaspBehaviorFlags> flags)](#toInteger-com.aspose.font.util.AsFoEnumSet-com.aspose.font.RangeGaspBehaviorFlags--) | Bayrak kümesine karşılık gelen tamsayı değerini döndürür. |
| [toString()](#toString--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [values()](#values--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GASP_DOGRAY {#GASP-DOGRAY}
```
public static final RangeGaspBehaviorFlags GASP_DOGRAY
```


Gri tonlamalı renderleme kullan (0x0002).

### GASP_GRIDFIT {#GASP-GRIDFIT}
```
public static final RangeGaspBehaviorFlags GASP_GRIDFIT
```


Izgara hizalama kullan (0x0001).

### GASP_SYMMETRIC_GRIDFIT {#GASP-SYMMETRIC-GRIDFIT}
```
public static final RangeGaspBehaviorFlags GASP_SYMMETRIC_GRIDFIT
```


ClearType simetrik yumuşatma ile ızgara hizalama kullan (0x0004). Yalnızca \_version 1 'gasp' içinde desteklenir.

### GASP_SYMMETRIC_SMOOTHING {#GASP-SYMMETRIC-SMOOTHING}
```
public static final RangeGaspBehaviorFlags GASP_SYMMETRIC_SMOOTHING
```


ClearType® ile çok eksenli yumuşatma kullan (0x0008). Yalnızca \_version 1 'gasp' içinde desteklenir.

### Reserved {#Reserved}
```
public static final RangeGaspBehaviorFlags Reserved
```


Ayrılmış bayraklar - 0 olarak ayarla (0xfff0).

### neither {#neither}
```
public static final RangeGaspBehaviorFlags neither
```


Çok büyük boyutlar için isteğe bağlı, tipik olarak ppem > 2048 (0x0000).

### <T>valueOf(Class<T> arg0, String arg1) {#-T-valueOf-java.lang.Class-T--java.lang.String-}
```
public static T <T>valueOf(Class<T> arg0, String arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Class<T> |  |
| arg1 | java.lang.String |  |

**Returns:**
T
### compareTo(E arg0) {#compareTo-E-}
```
public final int compareTo(E arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | E |  |

**Returns:**
int
### describeConstable() {#describeConstable--}
```
public final Optional<Enum.EnumDesc<E>> describeConstable()
```




**Returns:**
java.util.Optional<java.lang.Enum.EnumDesc<E>>
### equals(Object arg0) {#equals-java.lang.Object-}
```
public final boolean equals(Object arg0)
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
### getDeclaringClass() {#getDeclaringClass--}
```
public final Class<E> getDeclaringClass()
```




**Returns:**
java.lang.Class<E>
### getFlags(int value) {#getFlags-int-}
```
public static AsFoEnumSet<RangeGaspBehaviorFlags> getFlags(int value)
```


Bir tamsayı değerine karşılık gelen bayrak kümesini döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int | Tamsayı değeri. |

**Returns:**
[AsFoEnumSet](../../com.aspose.font.util/asfoenumset) - The set of flags corresponding to the integer value.
### hashCode() {#hashCode--}
```
public final int hashCode()
```




**Returns:**
int
### name() {#name--}
```
public final String name()
```




**Returns:**
java.lang.String
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### ordinal() {#ordinal--}
```
public final int ordinal()
```




**Returns:**
int
### toInteger(AsFoEnumSet<RangeGaspBehaviorFlags> flags) {#toInteger-com.aspose.font.util.AsFoEnumSet-com.aspose.font.RangeGaspBehaviorFlags--}
```
public static int toInteger(AsFoEnumSet<RangeGaspBehaviorFlags> flags)
```


Bayrak kümesine karşılık gelen tamsayı değerini döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bayraklar | com.aspose.font.util.AsFoEnumSet<com.aspose.font.RangeGaspBehaviorFlags> | Bir bayrak kümesi. |

**Returns:**
int - Bir bayrak kümesine karşılık gelen tamsayı değeri.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### valueOf(String name) {#valueOf-java.lang.String-}
```
public static RangeGaspBehaviorFlags valueOf(String name)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | java.lang.String |  |

**Returns:**
[RangeGaspBehaviorFlags](../../com.aspose.font/rangegaspbehaviorflags)
### values() {#values--}
```
public static RangeGaspBehaviorFlags[] values()
```




**Returns:**
com.aspose.font.RangeGaspBehaviorFlags[]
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

