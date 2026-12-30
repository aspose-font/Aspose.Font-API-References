---
title: "TtfToCffConversionOptions"
second_title: "مرجع Aspose.Font لـ Java API"
description: "يمثل خيارات تحويل خط TrueType إلى تنسيق CFF."
type: docs
weight: 121
url: /ar/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object، [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

يمثل خيارات تحويل خط TrueType إلى تنسيق CFF.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | يعيد اسم خط CFF الذي تم إنشاؤه عند تحويل خط TrueType إلى CFF. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | يعرض ما إذا كان سيتم إنشاء خط CFF مع مفتاح CID عند تحويل خط TrueType إلى CFF. |
| [getOrdering()](#getOrdering--) | يعيد مكوّن الترتيب (Ordering) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. |
| [getRegistry()](#getRegistry--) | يعيد مكوّن السجل (Registry) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. |
| [getSupplement()](#getSupplement--) | يعيد مكوّن الإضافة (Supplement) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | يعيد الاستراتيجية المستخدمة لتحديث السلاسل في بنية CFF String INDEX عند تحويل الخط من تنسيق TTF إلى CFF. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | يحدد اسم خط CFF الذي تم إنشاؤه عند تحويل خط TrueType إلى CFF. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | يحدد ما إذا كان سيتم إنشاء خط CFF مع مفتاح CID عند تحويل خط TrueType إلى CFF. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | يحدد مكوّن الترتيب (Ordering) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | يحدد مكوّن السجل (Registry) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. |
| [setSupplement(int value)](#setSupplement-int-) | يحدد مكوّن الإضافة (Supplement) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | يحدد الاستراتيجية المستخدمة لتحديث السلاسل في بنية CFF String INDEX عند تحويل الخط من تنسيق TTF إلى CFF. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfToCffConversionOptions() {#TtfToCffConversionOptions--}
```
public TtfToCffConversionOptions()
```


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
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


يعيد اسم خط CFF الذي تم إنشاؤه عند تحويل خط TrueType إلى CFF. إذا كان فارغًا، يتم استخدام اسم خط TrueType الأصلي.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getGenerateCIDKeyedFont() {#getGenerateCIDKeyedFont--}
```
public boolean getGenerateCIDKeyedFont()
```


يعرض ما إذا كان سيتم إنشاء خط CFF مع مفتاح CID عند تحويل خط TrueType إلى CFF. إذا كان true، يتم إنشاء خط CFF مع مفتاح CID، مما يسمح بالحفاظ على ما يصل إلى 65,535 رمزًا من الخط TrueType الأصلي، ولكن دون معلومات الترميز. إذا كان false، يتم إنشاء خط CFF عادي، مما يسمح بالحفاظ على معلومات الترميز، ولكن يحد عدد الرموز المشفرة إلى 255. القيمة الافتراضية هي true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


يعيد مكوّن الترتيب (Ordering) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. تُستخدم هذه القيمة فقط عندما يكون \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() هو true. القيمة الافتراضية هي \"Identity\".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


يعيد مكوّن السجل (Registry) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. تُستخدم هذه القيمة فقط عندما يكون \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() هو true. القيمة الافتراضية هي \"Adobe\".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


يعيد مكوّن الإضافة (Supplement) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. تُستخدم هذه القيمة فقط عندما يكون \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() هو true. القيمة الافتراضية هي 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


يعيد الاستراتيجية المستخدمة لتحديث السلاسل في بنية CFF String INDEX عند تحويل الخط من تنسيق TTF إلى CFF. الخيار [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates) يُستخدم افتراضيًا.

**Returns:**
[CffUpdateStringIndexStrategy](../../com.aspose.font/cffupdatestringindexstrategy)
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




### setCffFontName(String value) {#setCffFontName-java.lang.String-}
```
public void setCffFontName(String value)
```


يحدد اسم خط CFF الذي تم إنشاؤه عند تحويل خط TrueType إلى CFF. إذا كان فارغًا، يتم استخدام اسم خط TrueType الأصلي.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


يحدد ما إذا كان سيتم إنشاء خط CFF مع مفتاح CID عند تحويل خط TrueType إلى CFF. إذا كان true، يتم إنشاء خط CFF مع مفتاح CID، مما يسمح بالحفاظ على ما يصل إلى 65,535 رمزًا من الخط TrueType الأصلي، ولكن دون معلومات الترميز. إذا كان false، يتم إنشاء خط CFF عادي، مما يسمح بالحفاظ على معلومات الترميز، ولكن يحد عدد الرموز المشفرة إلى 255. القيمة الافتراضية هي true.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


يحدد مكوّن الترتيب (Ordering) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. تُستخدم هذه القيمة فقط عندما يكون \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() هو true. القيمة الافتراضية هي \"Identity\".

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


يحدد مكوّن السجل (Registry) من عامل ROS (السجل، الترتيب، الإضافة) للخط CFF المعتمد على CID الذي تم إنشاؤه. تُستخدم هذه القيمة فقط عندما يكون \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() هو true. القيمة الافتراضية هي \"Adobe\".

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


يحدد مكوّن الإضافة (Supplement) لمعامل ROS (Registry, Ordering, Supplement) للخط CFF المستند إلى CID المُولد. تُستخدم هذه القيمة فقط عندما يكون \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() صحيحًا. القيمة الافتراضية هي 0.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


يحدد الاستراتيجية المستخدمة لتحديث السلاسل في بنية CFF String INDEX عند تحويل الخط من تنسيق TTF إلى CFF.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [CffUpdateStringIndexStrategy](../../com.aspose.font/cffupdatestringindexstrategy) |  |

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

