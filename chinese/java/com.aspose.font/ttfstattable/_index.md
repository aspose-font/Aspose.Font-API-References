---
title: "TtfStatTable"
second_title: "Aspose.Font for Java API 参考"
description: 
type: docs
weight: 118
url: /zh/java/com.aspose.font/ttfstattable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfStatTable extends TtfTableBase
```
## 方法

| 方法 | 描述 |
| --- | --- |
| [addAxisRecord(AxisRecord axisRecord)](#addAxisRecord-com.aspose.font.AxisRecord-) | 向表中添加 Axis Record 结构。 |
| [addAxisValueTable(AxisValueTableBase axisValueTable)](#addAxisValueTable-com.aspose.font.AxisValueTableBase-) | 向表中添加 Axis Value Table 结构。 |
| [clearAxisRecords()](#clearAxisRecords--) | 从表中移除所有轴记录。 |
| [clearAxisValueTables()](#clearAxisValueTables--) | 从表中移除所有轴值表。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAxisRecords()](#getAxisRecords--) | 返回设计轴数组。 |
| [getAxisValueCount()](#getAxisValueCount--) | 返回轴值表的数量。 |
| [getAxisValueTables()](#getAxisValueTables--) | 返回 Axis Value Table 数组。 |
| [getClass()](#getClass--) |  |
| [getDesignAxisCount()](#getDesignAxisCount--) | 返回轴记录的数量。 |
| [getElidedFallbackName()](#getElidedFallbackName--) | 规范：当名称投射到特定字体模型后产生仅包含可省略元素的子族名称时，用作后备的名称。 |
| [getElidedFallbackNameId()](#getElidedFallbackNameId--) | 规范：当名称投射到特定字体模型后产生仅包含可省略元素的子族名称时，用作后备的名称 ID。 |
| [getOffset()](#getOffset--) | 获取自 sfnt 开始的偏移量。 |
| [getTag()](#getTag--) | 获取表标签。 |
| [getTtfTables()](#getTtfTables--) | 指向 TTF 表仓库的引用。 |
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


向表中添加 Axis Record 结构。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| axisRecord | [AxisRecord](../../com.aspose.font/axisrecord) | AxisRecord 结构 |

### addAxisValueTable(AxisValueTableBase axisValueTable) {#addAxisValueTable-com.aspose.font.AxisValueTableBase-}
```
public void addAxisValueTable(AxisValueTableBase axisValueTable)
```


向表中添加 Axis Value Table 结构。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| axisValueTable | [AxisValueTableBase](../../com.aspose.font/axisvaluetablebase) | 轴值表结构 |

### clearAxisRecords() {#clearAxisRecords--}
```
public void clearAxisRecords()
```


从表中移除所有轴记录。

### clearAxisValueTables() {#clearAxisValueTables--}
```
public void clearAxisValueTables()
```


从表中移除所有轴值表。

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
### getAxisRecords() {#getAxisRecords--}
```
public AxisRecord[] getAxisRecords()
```


返回设计轴数组。轴数组是类型为 Axis Record 的结构体数组。规范：轴记录提供单个设计轴的信息。

**Returns:**
com.aspose.font.AxisRecord[] - 设计轴数组。
### getAxisValueCount() {#getAxisValueCount--}
```
public int getAxisValueCount()
```


返回轴值表的数量。

**Returns:**
int - 轴值表的数量。
### getAxisValueTables() {#getAxisValueTables--}
```
public AxisValueTableBase[] getAxisValueTables()
```


返回 Axis Value Tables 数组。规范：Axis Value Tables 提供关于设计变体某特定轴上的特定样式属性值，或设计变体轴值组合的详细信息，以及这些值与用作子族名称元素的标签之间的关系。

**Returns:**
com.aspose.font.AxisValueTableBase[] - Axis Value Tables 数组。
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


返回轴记录的数量。规范：在包含 'fvar' 表的字体中，此值必须大于或等于 'fvar' 表中的 axisCount 值。对于所有字体，如果 axisValueCount 大于零，则必须大于零。

**Returns:**
int - 轴记录的数量。
### getElidedFallbackName() {#getElidedFallbackName--}
```
public String getElidedFallbackName()
```


规范：当名称投射到特定字体模型后产生仅包含可省略元素的子族名称时，用作后备的名称。

**Returns:**
java.lang.String - 当将名称投影到特定字体模型中产生仅包含可省略元素的子族名称时，用作回退的名称。
### getElidedFallbackNameId() {#getElidedFallbackNameId--}
```
public int getElidedFallbackNameId()
```


规范：当名称投射到特定字体模型后产生仅包含可省略元素的子族名称时，用作后备的名称 ID。

**Returns:**
int - 名称 ID。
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

