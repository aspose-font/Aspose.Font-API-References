---
title: "PDFType1EmbeddedFontDefinition"
second_title: "مرجع Aspose.Font لـ Java API"
description: 
type: docs
weight: 77
url: /ar/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | يحصل على مجموعة تعريفات الملفات. |
| [getFontName()](#getFontName--) | يعيد اسم الخط. |
| [getFontNames()](#getFontNames--) | يحصل على أسماء الخط كـ MultiLanguageString. |
| [getFontType()](#getFontType--) | يحصل على نوع الخط. |
| [getLength1()](#getLength1--) | معامل Length1 من الإدخالات الإضافية في قاموس دفق الخط المضمن. |
| [getLength2()](#getLength2--) | معامل Length2 من الإدخالات الإضافية في قاموس دفق الخط المضمن. |
| [getLength3()](#getLength3--) | معامل Length3 من الإدخالات الإضافية في قاموس دفق الخط المضمن. |
| [getPostscriptName()](#getPostscriptName--) | يحصل على اسم الخط Postscript. |
| [getPostscriptNames()](#getPostscriptNames--) | يحصل على أسماء الخط Postscript كـ MultiLanguageString. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | يعيد FontDefinition لمصدر دفق الخط ونوع الخط. |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | يعيد FontDefinition لملف الخط ونوع الخط. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | مصدر الدفق |
| length1 | int | معامل Length1 من الإدخالات الإضافية في قاموس تدفق الخط المضمن |
| length2 | int | معامل Length2 من الإدخالات الإضافية في قاموس تدفق الخط المضمن |
| length3 | int | معامل Length3 من الإدخالات الإضافية في قاموس تدفق الخط المضمن |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFileDefinitions() {#getFileDefinitions--}
```
public FontFileDefinition[] getFileDefinitions()
```


يحصل على مجموعة تعريفات الملفات.

**Returns:**
com.aspose.font.FontFileDefinition[] - مجموعة تعريفات الملفات.
### getFontName() {#getFontName--}
```
public String getFontName()
```


يعيد اسم الخط.

**Returns:**
java.lang.String - اسم الخط.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


يحصل على أسماء الخط كـ MultiLanguageString.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


يحصل على نوع الخط.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


معامل Length1 من الإدخالات الإضافية في قاموس تدفق الخط المضمن. الطول بالبايت للجزء غير المشفر من برنامج خط Type 1، أو برنامج خط TrueType الكامل، بعد فك تشفيره باستخدام المرشحات المحددة في إدخال Filter الخاص بالتدفق، إذا كان موجودًا.

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


معامل Length2 من الإدخالات الإضافية في قاموس تدفق الخط المضمن. الطول بالبايت للجزء المشفر من برنامج خط Type 1 بعد فك تشفيره باستخدام المرشحات المحددة في إدخال Filter الخاص بالتدفق.

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


معامل Length3 من الإدخالات الإضافية في قاموس تدفق الخط المضمن. الطول بالبايت للجزء الثابت المحتوى من برنامج خط Type 1 بعد فك تشفيره باستخدام المرشحات المحددة في إدخال Filter الخاص بالتدفق. إذا كان Length3 يساوي 0، فهذا يدل على أن 512 صفرًا و cleartomark لم يتم تضمينهما في برنامج خط FontFile ويجب إضافتهما بواسطة القارئ المتوافق.

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


يحصل على اسم الخط Postscript.

**Returns:**
java.lang.String - اسم خط Postscript.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


يحصل على أسماء الخط Postscript كـ MultiLanguageString.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Postscript Font names as a  MultiLanguageString .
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




### open(StreamSource source, FontType fontType) {#open-com.aspose.font.StreamSource-com.aspose.font.FontType-}
```
public static FontDefinition open(StreamSource source, FontType fontType)
```


يعيد FontDefinition لمصدر دفق الخط ونوع الخط.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | مصدر تدفق الخط. |
| fontType | [FontType](../../com.aspose.font/fonttype) | نوع Font. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


يعيد FontDefinition لملف الخط ونوع الخط.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| fileName | java.lang.String | اسم ملف Font. |
| fontType | [FontType](../../com.aspose.font/fonttype) | نوع Font. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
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

