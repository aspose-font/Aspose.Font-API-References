---
title: "TtfHheaTable"
second_title: "Aspose.Font for Java API 参考"
description: "表示 TTF 字体文件的 hhea 表。"
type: docs
weight: 109
url: /zh/java/com.aspose.font/ttfhheatable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfHheaTable extends TtfTableBase
```

表示 TTF 字体文件的 "hhea" 表。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdvanceWidthMax()](#getAdvanceWidthMax--) | 获取 uFWord advanceWidthMax 必须与水平度量保持一致。 |
| [getAscent()](#getAscent--) | 获取上升。 |
| [getCaretOffset()](#getCaretOffset--) | 获取 caret 的偏移。 |
| [getCaretSlopeRise()](#getCaretSlopeRise--) | 获取 caret slop rise。 |
| [getCaretSlopeRun()](#getCaretSlopeRun--) | 获取 caret slop run。 |
| [getClass()](#getClass--) |  |
| [getDescent()](#getDescent--) | 获取下降。 |
| [getLineGap()](#getLineGap--) | 获取 lineGap。 |
| [getMetricDataFormat()](#getMetricDataFormat--) | 获取度量数据的格式。 |
| [getMinLeftSideBearing()](#getMinLeftSideBearing--) | 获取 MinLeftSideBearing 值。 |
| [getMinRightSideBearing()](#getMinRightSideBearing--) | 获取 MinRightSideBearing 值。 |
| [getNumOfLongHorMetrics()](#getNumOfLongHorMetrics--) | 获取 uint16 numOfLongHorMetrics 度量表中 advance widths 的数量。 |
| [getOffset()](#getOffset--) | 获取自 sfnt 开始的偏移量。 |
| [getTag()](#getTag--) | 获取表标签。 |
| [getTtfTables()](#getTtfTables--) | 指向 TTF 表仓库的引用。 |
| [getVersion()](#getVersion--) | 获取 \_version。 |
| [getXMaxExtent()](#getXMaxExtent--) | 获取 XMaxExtent 值。 |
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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAdvanceWidthMax() {#getAdvanceWidthMax--}
```
public int getAdvanceWidthMax()
```


获取 uFWord advanceWidthMax 必须与水平度量保持一致。

**Returns:**
int - uFWord advanceWidthMax 必须与水平度量保持一致。
### getAscent() {#getAscent--}
```
public short getAscent()
```


获取上升。

**Returns:**
short - 上升。
### getCaretOffset() {#getCaretOffset--}
```
public short getCaretOffset()
```


获取 caret 的偏移。

**Returns:**
short - caret 的偏移。
### getCaretSlopeRise() {#getCaretSlopeRise--}
```
public short getCaretSlopeRise()
```


获取 caret slop rise。

**Returns:**
short - caret slop rise。
### getCaretSlopeRun() {#getCaretSlopeRun--}
```
public short getCaretSlopeRun()
```


获取 caret slop run。

**Returns:**
short - caret slop run。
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


获取下降。

**Returns:**
short - 下降。
### getLineGap() {#getLineGap--}
```
public short getLineGap()
```


获取 lineGap。

**Returns:**
short - lineGap。
### getMetricDataFormat() {#getMetricDataFormat--}
```
public short getMetricDataFormat()
```


获取度量数据的格式。

**Returns:**
short - 度量数据的格式。
### getMinLeftSideBearing() {#getMinLeftSideBearing--}
```
public short getMinLeftSideBearing()
```


获取 MinLeftSideBearing 值。

**Returns:**
short - MinLeftSideBearing 值。
### getMinRightSideBearing() {#getMinRightSideBearing--}
```
public short getMinRightSideBearing()
```


获取 MinRightSideBearing 值。

**Returns:**
short - MinRightSideBearing 值。
### getNumOfLongHorMetrics() {#getNumOfLongHorMetrics--}
```
public int getNumOfLongHorMetrics()
```


获取 uint16 numOfLongHorMetrics 度量表中 advance widths 的数量。

**Returns:**
int - UInt16 numOfLongHorMetrics 在度量表中的前进宽度数量。
### getOffset() {#getOffset--}
```
public long getOffset()
```


获取自 sfnt 开始的偏移量。

**Returns:**
long - 自 sfnt 开始的偏移量。
### getTag() {#getTag--}
```
public static String getTag()
```


获取表标签。

**Returns:**
java.lang.String - 表标签。
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


指向 TTF 表仓库的引用。

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getVersion() {#getVersion--}
```
public float getVersion()
```


获取 \_version。

**Returns:**
float - 表格格式 \_version。
### getXMaxExtent() {#getXMaxExtent--}
```
public short getXMaxExtent()
```


获取 XMaxExtent 值。

**Returns:**
short - XMaxExtent 值。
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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

