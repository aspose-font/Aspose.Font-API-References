---
title: "AxisRecord"
second_title: "مرجع Aspose.Font لـ Java API"
description: "يمثل بنية سجل المحور."
type: docs
weight: 10
url: /ar/java/com.aspose.font/axisrecord/
---
**Inheritance:**
java.lang.Object
```
public class AxisRecord
```

يمثل بنية Axis Record. المواصفة: سجل المحور يوفر معلومات حول محور تصميم واحد.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [AxisRecord(String tag, int axisNameId, int axisOrdering)](#AxisRecord-java.lang.String-int-int-) | المُنشئ |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAxisNameId()](#getAxisNameId--) | يرجع حقل axisNameID. |
| [getAxisOrdering()](#getAxisOrdering--) | يرجع حقل axisOrdering. |
| [getClass()](#getClass--) |  |
| [getTag()](#getTag--) | يرجع علامة تحدد محور التباين في التصميم. |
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


المُنشئ

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| علامة | java.lang.String | علامة، المواصفة: علامة تحدد محور التباين في التصميم |
| axisNameId | int | معرف الاسم للمدخلات في جدول 'name' التي توفر سلسلة عرض لهذا المحور |
| axisOrdering | int | القيمة التي يمكن للتطبيقات استخدامها لتحديد الترتيب الأساسي لأسماء الوجوه، أو لترتيب التسميات عند تكوين أسماء العائلة أو الوجوه. |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAxisNameId() {#getAxisNameId--}
```
public int getAxisNameId()
```


يرجع حقل axisNameID. المواصفة: حقل axisNameID يوفر معرف اسم يمكن استخدامه للحصول على سلاسل من جدول 'name' يمكن استخدامها للإشارة إلى المحور في واجهات المستخدم للتطبيق.

**Returns:**
int - حقل axisNameID.
### getAxisOrdering() {#getAxisOrdering--}
```
public int getAxisOrdering()
```


يرجع حقل axisOrdering. المواصفة: قيمة يمكن للتطبيقات استخدامها لتحديد الترتيب الأساسي لأسماء الوجوه، أو لترتيب التسميات عند تكوين أسماء العائلة أو الوجوه.

**Returns:**
int - حقل axisOrdering.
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


يرجع علامة تحدد محور التباين في التصميم. المواصفة: كل سجل محور يحتوي على علامة تحدد المحور. يجب أن تتبع قيم العلامات القواعد الخاصة بوسوم المحاور الموضحة في OpenType Design-Variation Axis Tag Registry.

**Returns:**
java.lang.String - علامة تحدد محور التباين في التصميم.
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

