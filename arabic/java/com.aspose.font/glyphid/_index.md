---
title: "GlyphId"
second_title: "مرجع Aspose.Font لـ Java API"
description: "يمثل معرّفات القوالب المتاحة في الخط."
type: docs
weight: 52
url: /ar/java/com.aspose.font/glyphid/
---
**Inheritance:**
java.lang.Object
```
public abstract class GlyphId
```

يمثل معرّفات القوالب المتاحة في الخط. معرّف القالب هو رقم فريد للقالب، يعتمد على نوع الخط. على سبيل المثال: معرّف Type1 هو اسم القالب، وهو مثال على فئة (GlyphStringId). معرّف TTF هو فهرس عدد صحيح، وهو مثال على فئة (GlyphUInt32Id).
## الطرق

| طريقة | الوصف |
| --- | --- |
| [equals(Object obj)](#equals-java.lang.Object-) | يرجع true إذا كان معرفا glyph اثنان غير متساويين. |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) | يعيد قيمة التجزئة (hashcode) للكائن. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(GlyphId obj1, Object obj2)](#op-Equality-com.aspose.font.GlyphId-java.lang.Object-) | يرجع true إذا كان معرفا glyph اثنان متساويين. |
| [op_Inequality(GlyphId obj1, Object obj2)](#op-Inequality-com.aspose.font.GlyphId-java.lang.Object-) | يرجع true إذا كان معرفا glyph اثنان غير متساويين. |
| [toGlyphStringId()](#toGlyphStringId--) | تحويل افتراضي إلى GlyphStringId. |
| [toGlyphUInt32Id()](#toGlyphUInt32Id--) | تحويل افتراضي إلى GlyphUInt32Id. |
| [toString()](#toString--) | يعيد تمثيل النص لمعرف الحرف. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


يرجع true إذا كان معرفا glyph اثنان غير متساويين.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | java.lang.Object | معرف الحرف للمقارنة به. |

**Returns:**
boolean - نتيجة المقارنة.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### hashCode() {#hashCode--}
```
public abstract int hashCode()
```


يعيد قيمة التجزئة (hashcode) للكائن.

**Returns:**
int - قيمة تجزئة (Hashcode) للكائن.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(GlyphId obj1, Object obj2) {#op-Equality-com.aspose.font.GlyphId-java.lang.Object-}
```
public static boolean op_Equality(GlyphId obj1, Object obj2)
```


يرجع true إذا كان معرفا glyph اثنان متساويين.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj1 | [GlyphId](../../com.aspose.font/glyphid) | معرف glyph الأول للمقارنة. |
| obj2 | java.lang.Object | معرف glyph الثاني للمقارنة. |

**Returns:**
boolean - نتيجة المقارنة.
### op_Inequality(GlyphId obj1, Object obj2) {#op-Inequality-com.aspose.font.GlyphId-java.lang.Object-}
```
public static boolean op_Inequality(GlyphId obj1, Object obj2)
```


يرجع true إذا كان معرفا glyph اثنان غير متساويين.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj1 | [GlyphId](../../com.aspose.font/glyphid) | معرف glyph الأول للمقارنة. |
| obj2 | java.lang.Object | معرف glyph الثاني للمقارنة. |

**Returns:**
boolean - نتيجة المقارنة.
### toGlyphStringId() {#toGlyphStringId--}
```
public GlyphStringId toGlyphStringId()
```


تحويل افتراضي إلى GlyphStringId. GlyphStringId يتجاوز لإرجاع النسخة.

**Returns:**
[GlyphStringId](../../com.aspose.font/glyphstringid) - null
### toGlyphUInt32Id() {#toGlyphUInt32Id--}
```
public GlyphUInt32Id toGlyphUInt32Id()
```


تحويل افتراضي إلى GlyphUInt32Id. GlyphUInt32Id يتجاوز لإرجاع المثيل.

**Returns:**
[GlyphUInt32Id](../../com.aspose.font/glyphuint32id) - null
### toString() {#toString--}
```
public abstract String toString()
```


يعيد تمثيل النص لمعرف الحرف.

**Returns:**
java.lang.String - معرف glyph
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

