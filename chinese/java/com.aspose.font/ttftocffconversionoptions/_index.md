---
title: "TtfToCffConversionOptions"
second_title: "Aspose.Font for Java API 参考"
description: "表示将 TrueType 字体转换为 CFF 格式的选项。"
type: docs
weight: 121
url: /zh/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

表示将 TrueType 字体转换为 CFF 格式的选项。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | 返回在将 TrueType 字体转换为 CFF 时创建的 CFF 字体的名称。 |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | 显示在将 TrueType 字体转换为 CFF 时是否生成 CID-keyed CFF 字体。 |
| [getOrdering()](#getOrdering--) | 返回为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Ordering 组件。 |
| [getRegistry()](#getRegistry--) | 返回为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Registry 组件。 |
| [getSupplement()](#getSupplement--) | 返回为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Supplement 组件。 |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | 返回在将字体从 TTF 转换为 CFF 格式时用于更新 CFF String INDEX 结构中字符串的策略。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | 指定在将 TrueType 字体转换为 CFF 时创建的 CFF 字体的名称。 |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | 指定在将 TrueType 字体转换为 CFF 时是否生成 CID-keyed CFF 字体。 |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | 指定为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Ordering 组件。 |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | 指定为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Registry 组件。 |
| [setSupplement(int value)](#setSupplement-int-) | 指定为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Supplement 组件。 |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | 指定在将字体从 TTF 转换为 CFF 格式时用于更新 CFF String INDEX 结构中字符串的策略。 |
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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


返回在将 TrueType 字体转换为 CFF 时创建的 CFF 字体的名称。如果为空，则使用原始 TrueType 字体的名称。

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


显示在将 TrueType 字体转换为 CFF 时是否生成 CID-keyed CFF 字体。如果为 true，则生成 CID-keyed CFF 字体，能够保留原始 TrueType 字体中最多 65,535 个字形，但不包含编码信息。如果为 false，则生成普通 CFF 字体，能够保留编码信息，但已编码的字形数量限制为 255。默认值为 true。

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


返回为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Ordering 组件。仅当 \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() 为 true 时使用此值。默认值为 "Identity"。

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


返回为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Registry 组件。仅当 \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() 为 true 时使用此值。默认值为 "Adobe"。

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


返回为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Supplement 组件。仅当 \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() 为 true 时使用此值。默认值为 0。

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


返回在将字体从 TTF 转换为 CFF 格式时用于更新 CFF String INDEX 结构中字符串的策略。默认使用 [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates) 选项。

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


指定在将 TrueType 字体转换为 CFF 时创建的 CFF 字体的名称。如果为空，则使用原始 TrueType 字体的名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


指定在将 TrueType 字体转换为 CFF 时是否生成 CID-keyed CFF 字体。如果为 true，则生成 CID-keyed CFF 字体，能够保留原始 TrueType 字体中最多 65,535 个字形，但不包含编码信息。如果为 false，则生成普通 CFF 字体，能够保留编码信息，但已编码的字形数量限制为 255。默认值为 true。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


指定为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Ordering 组件。仅当 \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() 为 true 时使用此值。默认值为 "Identity"。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


指定为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Registry 组件。仅当 \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() 为 true 时使用此值。默认值为 "Adobe"。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


指定为生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Supplement 组件。仅当 \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() 为 true 时使用此值。默认值为 0。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


指定在将字体从 TTF 转换为 CFF 格式时用于更新 CFF String INDEX 结构中字符串的策略。

**Parameters:**
| 参数 | 类型 | 描述 |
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

