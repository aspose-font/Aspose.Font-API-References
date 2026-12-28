---
title: "TtfVheaTable"
second_title: "مرجع Aspose.Font لـ Java API"
description: "يمثل جدول hhea لملف الخط TTF."
type: docs
weight: 123
url: /ar/java/com.aspose.font/ttfvheatable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfVheaTable extends TtfTableBase
```

يمثل جدول "hhea" لملف خط TTF.
## الطرق

| طريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdvanceHeightMax()](#getAdvanceHeightMax--) | يحصل على AdvanceHeightMax. |
| [getAscent()](#getAscent--) | يسترجع Ascent. |
| [getCaretOffset()](#getCaretOffset--) | يسترجع CaretOffset. |
| [getCaretSlopeRise()](#getCaretSlopeRise--) | يسترجع CaretSlopeRise. |
| [getCaretSlopeRun()](#getCaretSlopeRun--) | يسترجع CaretSlopeRun. |
| [getClass()](#getClass--) |  |
| [getDescent()](#getDescent--) | يسترجع Descent. |
| [getLineGap()](#getLineGap--) | يسترجع LineGap. |
| [getMetricDataFormat()](#getMetricDataFormat--) | يسترجع MetricDataFormat. |
| [getMinBottomSideBearing()](#getMinBottomSideBearing--) | يسترجع MinBottomSideBearing. |
| [getMinTopSideBearing()](#getMinTopSideBearing--) | يسترجع MinTopSideBearing. |
| [getNumOfLongVerMetrics()](#getNumOfLongVerMetrics--) | يسترجع MetricDataFormat. |
| [getOffset()](#getOffset--) | يحصل على الإزاحة من بداية sfnt. |
| [getTag()](#getTag--) | يحصل على علامة الجدول. |
| [getTtfTables()](#getTtfTables--) | مرجع إلى مستودع جدول TTF. |
| [getVersion()](#getVersion--) | يسترجع رقم الإصدار لجدول الرأس العمودي. |
| [getYMaxExtent()](#getYMaxExtent--) | يسترجع \_yMaxExtent. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAdvanceHeightMax() {#getAdvanceHeightMax--}
```
public short getAdvanceHeightMax()
```


يسترجع AdvanceHeightMax. أقصى قياس لارتفاع التقدم بوحدات FUnits الموجود في الخط.

**Returns:**
short - الـ AdvanceHeightMax.
### getAscent() {#getAscent--}
```
public short getAscent()
```


يسترجع Ascent. المسافة بوحدات FUnits من الخط الأوسط إلى السطر السابق\\u2019s \_descent.

**Returns:**
short - الـ Ascent.
### getCaretOffset() {#getCaretOffset--}
```
public short getCaretOffset()
```


يسترجع CaretOffset.

**Returns:**
short - الـ CaretOffset.
### getCaretSlopeRise() {#getCaretSlopeRise--}
```
public short getCaretSlopeRise()
```


يسترجع CaretSlopeRise.

**Returns:**
short - الـ CaretSlopeRise.
### getCaretSlopeRun() {#getCaretSlopeRun--}
```
public short getCaretSlopeRun()
```


يسترجع CaretSlopeRun.

**Returns:**
short - الـ CaretSlopeRun.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDescent() {#getDescent--}
```
public short getDescent()
```


يسترجع Descent. المسافة بوحدات FUnits من الخط الأوسط إلى السطر التالي\\u2019s \_ascent.

**Returns:**
short - الـ Descent.
### getLineGap() {#getLineGap--}
```
public short getLineGap()
```


يسترجع LineGap. الفجوة الطباعية العمودية لهذا الخط.

**Returns:**
short - الـ LineGap.
### getMetricDataFormat() {#getMetricDataFormat--}
```
public short getMetricDataFormat()
```


يسترجع MetricDataFormat.

**Returns:**
short - الـ MetricDataFormat.
### getMinBottomSideBearing() {#getMinBottomSideBearing--}
```
public short getMinBottomSideBearing()
```


يسترجع MinBottomSideBearing. الحد الأدنى لقياس الجانب السفلي الموجود في الخط، بوحدات FUnits.

**Returns:**
short - الـ MinBottomSideBearing.
### getMinTopSideBearing() {#getMinTopSideBearing--}
```
public short getMinTopSideBearing()
```


يحصل على MinTopSideBearing. الحد الأدنى لقياس الجانب العلوي الموجود في الخط، بوحدات FUnits.

**Returns:**
short - الـ MinTopSideBearing.
### getNumOfLongVerMetrics() {#getNumOfLongVerMetrics--}
```
public int getNumOfLongVerMetrics()
```


يحصل على MetricDataFormat. عدد الارتفاعات المتقدمة في جدول المقاييس العمودية.

**Returns:**
int - الـ MetricDataFormat.
### getOffset() {#getOffset--}
```
public long getOffset()
```


يحصل على الإزاحة من بداية sfnt.

**Returns:**
long - الإزاحة من بداية sfnt.
### getTag() {#getTag--}
```
public static String getTag()
```


يحصل على علامة الجدول.

**Returns:**
java.lang.String - الـ tag.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


مرجع إلى مستودع جدول TTF.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getVersion() {#getVersion--}
```
public Version16Dot16 getVersion()
```


يسترجع رقم الإصدار لجدول الرأس العمودي.

**Returns:**
[Version16Dot16](../../com.aspose.font/version16dot16) - The Version number of the vertical header table.
### getYMaxExtent() {#getYMaxExtent--}
```
public short getYMaxExtent()
```


يسترجع \_yMaxExtent.

**Returns:**
short - الـ \_yMaxExtent.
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

