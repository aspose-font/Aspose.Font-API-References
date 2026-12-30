---
title: "TtfStatTable"
second_title: "مرجع Aspose.Font لـ Java API"
description: 
type: docs
weight: 118
url: /ar/java/com.aspose.font/ttfstattable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfStatTable extends TtfTableBase
```
## الطرق

| طريقة | الوصف |
| --- | --- |
| [addAxisRecord(AxisRecord axisRecord)](#addAxisRecord-com.aspose.font.AxisRecord-) | يضيف بنية Axis Record إلى الجدول. |
| [addAxisValueTable(AxisValueTableBase axisValueTable)](#addAxisValueTable-com.aspose.font.AxisValueTableBase-) | يضيف بنية Axis Value Table إلى الجدول. |
| [clearAxisRecords()](#clearAxisRecords--) | يزيل جميع سجلات المحور من الجدول. |
| [clearAxisValueTables()](#clearAxisValueTables--) | يزيل جميع جداول قيم المحور من الجدول. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAxisRecords()](#getAxisRecords--) | يرجع مصفوفة محاور التصميم. |
| [getAxisValueCount()](#getAxisValueCount--) | يرجع عدد جداول قيم المحور. |
| [getAxisValueTables()](#getAxisValueTables--) | يرجع مصفوفة من جداول قيم المحور. |
| [getClass()](#getClass--) |  |
| [getDesignAxisCount()](#getDesignAxisCount--) | يرجع عدد سجلات المحور. |
| [getElidedFallbackName()](#getElidedFallbackName--) | Spec: الاسم المستخدم كبديل عندما ينتج إسقاط الأسماء في نموذج خط معين اسم عائلة فرعية يحتوي فقط على عناصر يمكن حذفها. |
| [getElidedFallbackNameId()](#getElidedFallbackNameId--) | Spec: معرف الاسم المستخدم كبديل عندما ينتج إسقاط الأسماء في نموذج خط معين اسم عائلة فرعية يحتوي فقط على عناصر يمكن حذفها. |
| [getOffset()](#getOffset--) | يحصل على الإزاحة من بداية sfnt. |
| [getTag()](#getTag--) | يحصل على علامة الجدول. |
| [getTtfTables()](#getTtfTables--) | مرجع إلى مستودع جدول TTF. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### addAxisRecord(AxisRecord axisRecord) {#addAxisRecord-com.aspose.font.AxisRecord-}
```
public void addAxisRecord(AxisRecord axisRecord)
```


يضيف بنية Axis Record إلى الجدول.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| axisRecord | [AxisRecord](../../com.aspose.font/axisrecord) | هيكل AxisRecord |

### addAxisValueTable(AxisValueTableBase axisValueTable) {#addAxisValueTable-com.aspose.font.AxisValueTableBase-}
```
public void addAxisValueTable(AxisValueTableBase axisValueTable)
```


يضيف بنية Axis Value Table إلى الجدول.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| axisValueTable | [AxisValueTableBase](../../com.aspose.font/axisvaluetablebase) | هيكل جدول قيم المحور |

### clearAxisRecords() {#clearAxisRecords--}
```
public void clearAxisRecords()
```


يزيل جميع سجلات المحور من الجدول.

### clearAxisValueTables() {#clearAxisValueTables--}
```
public void clearAxisValueTables()
```


يزيل جميع جداول قيم المحور من الجدول.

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
### getAxisRecords() {#getAxisRecords--}
```
public AxisRecord[] getAxisRecords()
```


يعيد مصفوفة محاور التصميم. مصفوفة المحاور هي مصفوفة من الهياكل من النوع Axis Record. المواصفات: سجل المحور يوفر معلومات حول محور تصميم واحد.

**Returns:**
com.aspose.font.AxisRecord[] - مصفوفة محاور التصميم.
### getAxisValueCount() {#getAxisValueCount--}
```
public int getAxisValueCount()
```


يرجع عدد جداول قيم المحور.

**Returns:**
int - عدد جداول قيم المحور.
### getAxisValueTables() {#getAxisValueTables--}
```
public AxisValueTableBase[] getAxisValueTables()
```


يعيد مصفوفة من Axis Value Tables. المواصفات: Axis Value Tables توفر تفاصيل حول قيمة سمة نمط معينة على محور محدد من تنوع التصميم، أو مجموعة من قيم محاور تنوع التصميم، والعلاقة بين تلك القيم والملصقات المستخدمة كعناصر في أسماء الفروع.

**Returns:**
com.aspose.font.AxisValueTableBase[] - مصفوفة من Axis Value Tables.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDesignAxisCount() {#getDesignAxisCount--}
```
public int getDesignAxisCount()
```


يعيد عدد سجلات المحور. المواصفات: في خط يحتوي على جدول 'fvar'، يجب أن تكون هذه القيمة أكبر من أو تساوي قيمة axisCount في جدول 'fvar'. في جميع الخطوط، يجب أن تكون أكبر من الصفر إذا كان axisValueCount أكبر من الصفر.

**Returns:**
int - عدد سجلات المحور.
### getElidedFallbackName() {#getElidedFallbackName--}
```
public String getElidedFallbackName()
```


Spec: الاسم المستخدم كبديل عندما ينتج إسقاط الأسماء في نموذج خط معين اسم عائلة فرعية يحتوي فقط على عناصر يمكن حذفها.

**Returns:**
java.lang.String - الاسم المستخدم كاحتياطي عندما ينتج إسقاط الأسماء في نموذج خط معين اسم فرعي يحتوي فقط على عناصر يمكن حذفها.
### getElidedFallbackNameId() {#getElidedFallbackNameId--}
```
public int getElidedFallbackNameId()
```


Spec: معرف الاسم المستخدم كبديل عندما ينتج إسقاط الأسماء في نموذج خط معين اسم عائلة فرعية يحتوي فقط على عناصر يمكن حذفها.

**Returns:**
int - معرف الاسم.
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
java.lang.String - علامة الجدول.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


مرجع إلى مستودع جدول TTF.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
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

