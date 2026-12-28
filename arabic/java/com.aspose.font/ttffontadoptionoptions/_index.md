---
title: "TtfFontAdoptionOptions"
second_title: "مرجع Aspose.Font لـ Java API"
description: "يحدد طريقة لإنشاء الخطوط"
type: docs
weight: 103
url: /ar/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

يحدد طريقة لإنشاء الخطوط
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | ينشئ كائن تبني خط جديد |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | ينشئ كائن تبني خط جديد |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | ينشئ كائن تبني خط جديد |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | يضبط خيارًا لتبني هياكل التلميح الشائعة أثناء إنشاء خط جديد |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | عند التفعيل، يحدد أن كائن FontDefinition يجب أن يُنسخ من الخط المصدر. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | عند التفعيل، يحدد أن كائن FontDefinition يجب أن يُنسخ من الخط المصدر. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


ينشئ كائن تبني خط جديد

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


ينشئ كائن تبني خط جديد

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| adoptHinting | boolean | يعلن عن السلوك في الحالة التي قد يتم فيها اعتماد هياكل التلميح الشائعة أثناء إنشاء خط جديد، إذا كان صحيحًا - يجب اعتماد هياكل التلميح الشائعة |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


ينشئ كائن تبني خط جديد

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| adoptHinting | boolean | يعلن عن السلوك في الحالة التي قد يتم فيها اعتماد هياكل التلميح الشائعة أثناء إنشاء خط جديد، إذا كان صحيحًا - يجب اعتماد هياكل التلميح الشائعة. |
| copyFontDefinition | boolean | يحدد نسخ كائن FontDefinition من الخط الأصلي. |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


يضبط خيارًا لتبني هياكل التلميح الشائعة أثناء إنشاء خط جديد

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
### isCopyFontDefinition() {#isCopyFontDefinition--}
```
public boolean isCopyFontDefinition()
```


عند التمكين، يحدد أن كائن FontDefinition يجب أن يُنسخ من الخط المصدر. بشكل افتراضي، لا يتم نسخ كائن FontDefinition عند إنشاء خط TrueType جديد من الأصل، لأن الخط المُنشأ حديثًا ليس نسخة 100٪ من الأصل، مما قد يؤدي إلى عدم اتساق منطقي عندما لا تكون الخطوط متطابقة، لكن كائنات FontDefinition الخاصة بها متطابقة. ومع ذلك، في العديد من سيناريوهات إنشاء الخطوط من الضروري تخزين معلومات FontDefinition من الخط المصدر، وهذا العلم يوفر تلك القدرة. بتعيينه، تقبل خطر عدم الاتساق المنطقي المحتمل المذكور أعلاه. القيمة الافتراضية false.

**Returns:**
منطقي - true إذا كان نسخ تعريف الخط مفعلاً
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAdoptHinting(boolean value) {#setAdoptHinting-boolean-}
```
public void setAdoptHinting(boolean value)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


عند التمكين، يحدد أن كائن FontDefinition يجب أن يُنسخ من الخط المصدر. بشكل افتراضي، لا يتم نسخ كائن FontDefinition عند إنشاء خط TrueType جديد من الأصل، لأن الخط المُنشأ حديثًا ليس نسخة 100٪ من الأصل، مما قد يؤدي إلى عدم اتساق منطقي عندما لا تكون الخطوط متطابقة، لكن كائنات FontDefinition الخاصة بها متطابقة. ومع ذلك، في العديد من سيناريوهات إنشاء الخطوط من الضروري تخزين معلومات FontDefinition من الخط المصدر، وهذا العلم يوفر تلك القدرة. بتعيينه، تقبل خطر عدم الاتساق المنطقي المحتمل المذكور أعلاه. القيمة الافتراضية false.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| copyFontDefinition | boolean | القيمة لتعيينها |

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

