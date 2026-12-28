---
title: "CompositeGlyph"
second_title: "مرجع Aspose.Font لـ Java API"
description: "يمثل glyph مركب للخط."
type: docs
weight: 25
url: /ar/java/com.aspose.font/compositeglyph/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.Glyph](../../com.aspose.font/glyph)
```
public class CompositeGlyph extends Glyph
```

يمثل glyph مركب للخط.
## الطرق

| طريقة | الوصف |
| --- | --- |
| [clone()](#clone--) | يعيد نسخة من الرمز. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getComponents()](#getComponents--) | يحصل على قائمة المكونات. |
| [getGlyphBBox()](#getGlyphBBox--) | يحصل على BBox الرمز. |
| [getLeftSidebearingX()](#getLeftSidebearingX--) | يحصل على إحداثي x للجانب الحامل للرمز. |
| [getLeftSidebearingY()](#getLeftSidebearingY--) | يحصل على إحداثي y للجانب الحامل للرمز. |
| [getPath()](#getPath--) | يحصل على مسار الرمز. |
| [getSourceResolution()](#getSourceResolution--) | يحصل على دقة مجموعة الأوامر المصدر. |
| [getState()](#getState--) | يحصل على حالة الرمز. |
| [getWidthVectorX()](#getWidthVectorX--) | يحصل على متجه عرض الرمز. |
| [getWidthVectorY()](#getWidthVectorY--) | يحصل على متجه عرض الرمز. |
| [hashCode()](#hashCode--) |  |
| [isEmpty()](#isEmpty--) | صحيح إذا كان الرمز لا يحتوي على تعليمات رسم. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clone() {#clone--}
```
public Object clone()
```


يعيد نسخة من الرمز.

**Returns:**
java.lang.Object - نسخة من Glyph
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
### getComponents() {#getComponents--}
```
public CompositeGlyphComponentList getComponents()
```


يحصل على قائمة المكونات.

**Returns:**
[CompositeGlyphComponentList](../../com.aspose.font/compositeglyphcomponentlist) - Components list.
### getGlyphBBox() {#getGlyphBBox--}
```
public FontBBox getGlyphBBox()
```


يحصل على BBox الرمز.

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - Glyph BBox
### getLeftSidebearingX() {#getLeftSidebearingX--}
```
public double getLeftSidebearingX()
```


يحصل على إحداثي x للجانب الحامل للرمز.

**Returns:**
double - إحداثي x للجانب الجانبي للرمز.
### getLeftSidebearingY() {#getLeftSidebearingY--}
```
public double getLeftSidebearingY()
```


يحصل على إحداثي y للجانب الحامل للرمز.

**Returns:**
double - إحداثي y للجانب الجانبي للرمز.
### getPath() {#getPath--}
```
public SegmentPath getPath()
```


يحصل على مسار الرمز.

**Returns:**
[SegmentPath](../../com.aspose.font/segmentpath) - Glyph path.
### getSourceResolution() {#getSourceResolution--}
```
public int getSourceResolution()
```


يحصل على دقة مجموعة الأوامر المصدر.

**Returns:**
int - دقة مجموعة الأوامر المصدر.
### getState() {#getState--}
```
public GlyphState getState()
```


يحصل على حالة الرمز.

**Returns:**
[GlyphState](../../com.aspose.font/glyphstate) - Glyph state.
### getWidthVectorX() {#getWidthVectorX--}
```
public double getWidthVectorX()
```


يحصل على متجه عرض الرمز. الإحداثي x.

**Returns:**
double - متجه عرض الرمز. الإحداثي x.
### getWidthVectorY() {#getWidthVectorY--}
```
public double getWidthVectorY()
```


يحصل على متجه عرض الرمز. الإحداثي y.

**Returns:**
double - متجه عرض الرمز. الإحداثي y.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isEmpty() {#isEmpty--}
```
public boolean isEmpty()
```


صحيح إذا كان الرمز لا يحتوي على تعليمات رسم.

**Returns:**
boolean - صحيح إذا كان الرمز لا يحتوي على تعليمات رسم.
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

