---
title: "TtfHeadTable"
second_title: "مرجع Aspose.Font لـ Java API"
description: "يمثل جدول الرأس لملف الخط TTF."
type: docs
weight: 108
url: /ar/java/com.aspose.font/ttfheadtable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfHeadTable extends TtfTableBase
```

يمثل جدول "head" لملف خط TTF.
## الطرق

| طريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCheckSumAdjustment()](#getCheckSumAdjustment--) | يحصل على تعديل مجموع التحقق uint32. |
| [getClass()](#getClass--) |  |
| [getCreated()](#getCreated--) | يحصل على تاريخ دولي تم إنشاؤه longDateTime. |
| [getFlags()](#getFlags--) | يحصل على العلامات uint16. |
| [getFontDirectionHint()](#getFontDirectionHint--) | يحصل على int16 fontDirectionHint. 0 رموز ذات اتجاه مختلط؛ 1 رموز من اليسار إلى اليمين فقط بقوة؛ 2 مثل 1 ولكن يحتوي أيضًا على محايدات؛ -1 رموز من اليمين إلى اليسار فقط بقوة؛ -2 مثل -1 ولكن يحتوي أيضًا على محايدات. |
| [getFontRevision()](#getFontRevision--) | احصل على نسخة الخط الثابتة fontRevision التي يحددها صانع الخط. |
| [getGlyphDataFormat()](#getGlyphDataFormat--) | يحصل على int16 glyphDataFormat 0 للتنسيق الحالي. |
| [getIndexToLocFormat()](#getIndexToLocFormat--) | يحصل على int16 indexToLocFormat 0 للمواضع القصيرة، 1 للمواضع الطويلة. |
| [getLowestRecPPEM()](#getLowestRecPPEM--) | يحصل على uint16 lowestRecPPEM أصغر حجم قابل للقراءة بالبكسل. |
| [getMacStyle()](#getMacStyle--) | يحصل على uint16 macStyle. |
| [getMagicNumber()](#getMagicNumber--) | يحصل على uint32 magicNumber مُعيّن إلى 0x5F0F3CF5. |
| [getModified()](#getModified--) | يحصل على longDateTime تاريخ دولي معدل. |
| [getOffset()](#getOffset--) | يحصل على الإزاحة من بداية sfnt. |
| [getTag()](#getTag--) | يحصل على علامة الجدول. |
| [getTtfTables()](#getTtfTables--) | مرجع إلى مستودع جدول TTF. |
| [getUnitsPerEM()](#getUnitsPerEM--) | يحصل على uint16 unitsPerEM النطاق من 64 إلى 16384. |
| [getVersion()](#getVersion--) | تم إصلاح \_version 0x00010000 إذا (\_version 1.0). |
| [getXMax()](#getXMax--) | يحصل على FWord xMax لجميع صناديق حدود الحروف. |
| [getXMin()](#getXMin--) | يحصل على FWord xMin لجميع صناديق حدود الحروف. |
| [getYMax()](#getYMax--) | يحصل على FWord yMax لجميع صناديق حدود الحروف. |
| [getYMin()](#getYMin--) | يحصل على FWord yMin لجميع صناديق حدود الحروف. |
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
### getCheckSumAdjustment() {#getCheckSumAdjustment--}
```
public long getCheckSumAdjustment()
```


يحصل على uint32 checkSumAdjustment. لحسابه: اضبطه إلى 0، احسب المجموع الاختباري لجدول 'head' وضعه في دليل الجداول، اجمع الخط بأكمله كـ uint32، ثم خزن B1B0AFBA - المجموع. المجموع الاختباري لجدول 'head' لن يكون خاطئًا. هذا مقبول.

**Returns:**
long - Uint32 checkSumAdjustment.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCreated() {#getCreated--}
```
public Date getCreated()
```


يحصل على تاريخ دولي تم إنشاؤه longDateTime.

**Returns:**
java.util.Date - LongDateTime تاريخ دولي تم إنشاؤه.
### getFlags() {#getFlags--}
```
public int getFlags()
```


يحصل على العلامات uint16.

**Returns:**
int - UInt16 flags.
### getFontDirectionHint() {#getFontDirectionHint--}
```
public short getFontDirectionHint()
```


يحصل على int16 fontDirectionHint. 0 رموز ذات اتجاه مختلط؛ 1 رموز من اليسار إلى اليمين فقط بقوة؛ 2 مثل 1 ولكن يحتوي أيضًا على محايدات؛ -1 رموز من اليمين إلى اليسار فقط بقوة؛ -2 مثل -1 ولكن يحتوي أيضًا على محايدات.

**Returns:**
short - Int16 fontDirectionHint.
### getFontRevision() {#getFontRevision--}
```
public float getFontRevision()
```


احصل على نسخة الخط الثابتة fontRevision التي يحددها صانع الخط.

**Returns:**
float - Fixed fontRevision مُعيّن من قبل صانع الخط.
### getGlyphDataFormat() {#getGlyphDataFormat--}
```
public short getGlyphDataFormat()
```


يحصل على int16 glyphDataFormat 0 للتنسيق الحالي.

**Returns:**
short - Int16 glyphDataFormat 0 للتنسيق الحالي.
### getIndexToLocFormat() {#getIndexToLocFormat--}
```
public short getIndexToLocFormat()
```


يحصل على int16 indexToLocFormat 0 للمواضع القصيرة، 1 للمواضع الطويلة.

**Returns:**
short - Int16 indexToLocFormat 0 للمواضع القصيرة، 1 للمواضع الطويلة.
### getLowestRecPPEM() {#getLowestRecPPEM--}
```
public int getLowestRecPPEM()
```


يحصل على uint16 lowestRecPPEM أصغر حجم قابل للقراءة بالبكسل.

**Returns:**
int - UInt16 lowestRecPPEM أصغر حجم قابل للقراءة بالبكسل.
### getMacStyle() {#getMacStyle--}
```
public int getMacStyle()
```


يحصل على uint16 macStyle.

**Returns:**
int - UInt16 macStyle.
### getMagicNumber() {#getMagicNumber--}
```
public long getMagicNumber()
```


يحصل على uint32 magicNumber مُعيّن إلى 0x5F0F3CF5.

**Returns:**
long - UInt32 magicNumber مُعيّن إلى 0x5F0F3CF5.
### getModified() {#getModified--}
```
public Date getModified()
```


يحصل على longDateTime تاريخ دولي معدل.

**Returns:**
java.util.Date - LongDateTime تاريخ دولي معدل.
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
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


يحصل على uint16 unitsPerEM النطاق من 64 إلى 16384.

**Returns:**
long - UInt16 unitsPerEM النطاق من 64 إلى 16384.
### getVersion() {#getVersion--}
```
public float getVersion()
```


تم إصلاح \_version 0x00010000 إذا (\_version 1.0).

**Returns:**
float - Fixed \\_version 0x00010000 إذا (\\_version 1.0).
### getXMax() {#getXMax--}
```
public short getXMax()
```


يحصل على FWord xMax لجميع صناديق حدود الحروف.

**Returns:**
قصير - FWord xMax لجميع صناديق حدود الحروف.
### getXMin() {#getXMin--}
```
public short getXMin()
```


يحصل على FWord xMin لجميع صناديق حدود الحروف.

**Returns:**
قصير - FWord xMin لجميع صناديق حدود الحروف.
### getYMax() {#getYMax--}
```
public short getYMax()
```


يحصل على FWord yMax لجميع صناديق حدود الحروف.

**Returns:**
قصير - FWord yMax لجميع صناديق حدود الحروف.
### getYMin() {#getYMin--}
```
public short getYMin()
```


يحصل على FWord yMin لجميع صناديق حدود الحروف.

**Returns:**
قصير - FWord yMin لجميع صناديق حدود الحروف.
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

