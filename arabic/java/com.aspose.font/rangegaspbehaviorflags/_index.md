---
title: "RangeGaspBehaviorFlags"
second_title: "مرجع Aspose.Font لـ Java API"
description: "علامات تصف سلوك المرسّخ المطلوب."
type: docs
weight: 153
url: /ar/java/com.aspose.font/rangegaspbehaviorflags/
---
**Inheritance:**
java.lang.Object, java.lang.Enum
```
public enum RangeGaspBehaviorFlags extends Enum<RangeGaspBehaviorFlags>
```

علامات تصف سلوك المرسّخ المطلوب.
## الحقول

| حقل | الوصف |
| --- | --- |
| [GASP_DOGRAY](#GASP-DOGRAY) | استخدم العرض بتدرج الرمادي (0x0002). |
| [GASP_GRIDFIT](#GASP-GRIDFIT) | استخدم ضبط الشبكة (0x0001). |
| [GASP_SYMMETRIC_GRIDFIT](#GASP-SYMMETRIC-GRIDFIT) | استخدم ضبط الشبكة مع تنعيم متماثل ClearType (0x0004). |
| [GASP_SYMMETRIC_SMOOTHING](#GASP-SYMMETRIC-SMOOTHING) | استخدم التنعيم على محاور متعددة مع ClearType® (0x0008). |
| [Reserved](#Reserved) | الأعلام المحجوزة - اضبطها إلى 0 (0xfff0). |
| [neither](#neither) | اختياري للأحجام الكبيرة جداً، عادةً ppem > 2048 (0x0000). |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [<T>valueOf(Class<T> arg0, String arg1)](#-T-valueOf-java.lang.Class-T--java.lang.String-) |  |
| [compareTo(E arg0)](#compareTo-E-) |  |
| [describeConstable()](#describeConstable--) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDeclaringClass()](#getDeclaringClass--) |  |
| [getFlags(int value)](#getFlags-int-) | يعيد مجموعة من الأعلام المقابلة لقيمة عددية. |
| [hashCode()](#hashCode--) |  |
| [name()](#name--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [ordinal()](#ordinal--) |  |
| [toInteger(AsFoEnumSet<RangeGaspBehaviorFlags> flags)](#toInteger-com.aspose.font.util.AsFoEnumSet-com.aspose.font.RangeGaspBehaviorFlags--) | يعيد القيمة العددية المقابلة لمجموعة من الأعلام. |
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


استخدم العرض بتدرج الرمادي (0x0002).

### GASP_GRIDFIT {#GASP-GRIDFIT}
```
public static final RangeGaspBehaviorFlags GASP_GRIDFIT
```


استخدم ضبط الشبكة (0x0001).

### GASP_SYMMETRIC_GRIDFIT {#GASP-SYMMETRIC-GRIDFIT}
```
public static final RangeGaspBehaviorFlags GASP_SYMMETRIC_GRIDFIT
```


استخدم ضبط الشبكة مع تنعيم متماثل ClearType (0x0004). مدعوم فقط في \_version 1 'gasp'.

### GASP_SYMMETRIC_SMOOTHING {#GASP-SYMMETRIC-SMOOTHING}
```
public static final RangeGaspBehaviorFlags GASP_SYMMETRIC_SMOOTHING
```


استخدم التنعيم على محاور متعددة مع ClearType® (0x0008). مدعوم فقط في \_version 1 'gasp'.

### Reserved {#Reserved}
```
public static final RangeGaspBehaviorFlags Reserved
```


الأعلام المحجوزة - اضبطها إلى 0 (0xfff0).

### neither {#neither}
```
public static final RangeGaspBehaviorFlags neither
```


اختياري للأحجام الكبيرة جداً، عادةً ppem > 2048 (0x0000).

### <T>valueOf(Class<T> arg0, String arg1) {#-T-valueOf-java.lang.Class-T--java.lang.String-}
```
public static T <T>valueOf(Class<T> arg0, String arg1)
```




**Parameters:**
| معامل | نوع | الوصف |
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
| معامل | نوع | الوصف |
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
| معامل | نوع | الوصف |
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


يعيد مجموعة من الأعلام المقابلة لقيمة عددية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | int | القيمة العددية. |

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


يعيد القيمة العددية المقابلة لمجموعة من الأعلام.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| الأعلام | com.aspose.font.util.AsFoEnumSet<com.aspose.font.RangeGaspBehaviorFlags> | مجموعة من الأعلام. |

**Returns:**
int - القيمة العددية المقابلة لمجموعة من الأعلام.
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
| معامل | نوع | الوصف |
| --- | --- | --- |
| الاسم | java.lang.String |  |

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
| معامل | نوع | الوصف |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

