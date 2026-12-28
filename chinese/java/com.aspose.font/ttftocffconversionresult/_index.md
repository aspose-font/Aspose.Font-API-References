---
title: "TtfToCffConversionResult"
second_title: "Aspose.Font for Java API 参考"
description: "表示将 TrueType 字体转换为 CFF 格式的结果。"
type: docs
weight: 122
url: /zh/java/com.aspose.font/ttftocffconversionresult/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontConversionResult](../../com.aspose.font/fontconversionresult)
```
public class TtfToCffConversionResult extends FontConversionResult
```

表示将 TrueType 字体转换为 CFF 格式的结果。

包含已转换的 CFF 字体以及特定于 TrueType 到 CFF 转换的附加信息。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCodeToCidMap()](#getCodeToCidMap--) | 获取源 TrueType 字体的字符代码与转换后的 CID-keyed CFF 字体的 CID 之间的映射。 |
| [getFont()](#getFont--) | 获取转换操作生成的字体。 |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCodeToCidMap() {#getCodeToCidMap--}
```
public Map<Long,Long> getCodeToCidMap()
```


获取源 TrueType 字体的字符代码与转换后的 CID-keyed CFF 字体的 CID 之间的映射。

当字体转换为 CID-keyed CFF 字体时，可获取该映射。

**Returns:**
java.util.Map<java.lang.Long,java.lang.Long>
### getFont() {#getFont--}
```
public Font getFont()
```


获取转换操作生成的字体。

**Returns:**
[Font](../../com.aspose.font/font)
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

