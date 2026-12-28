---
title: "TtfFontAdoptionOptions"
second_title: "Aspose.Font for Java API 参考"
description: "定义了一种创建字体的方法"
type: docs
weight: 103
url: /zh/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

定义了一种创建字体的方法
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | 创建新的字体采用对象 |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | 创建新的字体采用对象 |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | 创建新的字体采用对象 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | 设置一个选项，以在新字体创建期间采用通用 hinting 结构 |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | 启用时，指定应从源字体复制 FontDefinition 对象。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | 启用时，指定应从源字体复制 FontDefinition 对象。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


创建新的字体采用对象

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


创建新的字体采用对象

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| adoptHinting | boolean | 声明在新字体创建期间可能采用通用 hinting 结构的情况的行为；如果为 true，则必须采用通用 hinting 结构 |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


创建新的字体采用对象

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| adoptHinting | boolean | 声明在新字体创建期间可能采用通用 hinting 结构的情况的行为；如果为 true，则必须采用通用 hinting 结构 |
| copyFontDefinition | boolean | 指定从原始字体复制 FontDefinition 对象。 |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


设置一个选项，以在新字体创建期间采用通用 hinting 结构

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


启用时，指定应从源字体复制 FontDefinition 对象。默认情况下，在从原始字体创建新 TrueType 字体时不会复制 FontDefinition 对象，因为新创建的字体并非原始字体的 100% 副本，这可能导致逻辑不一致——当字体本身不相同但它们的 FontDefinition 对象相同时。然而，在许多字体创建场景中，需要从源字体存储 FontDefinition 信息，此标志提供了该功能。设置此标志即表示您接受上述可能的逻辑不一致风险。默认值为 false。

**Returns:**
布尔值 - 如果已启用字体定义复制则为 true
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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


启用时，指定应从源字体复制 FontDefinition 对象。默认情况下，在从原始字体创建新 TrueType 字体时不会复制 FontDefinition 对象，因为新创建的字体并非原始字体的 100% 副本，这可能导致逻辑不一致——当字体本身不相同但它们的 FontDefinition 对象相同时。然而，在许多字体创建场景中，需要从源字体存储 FontDefinition 信息，此标志提供了该功能。设置此标志即表示您接受上述可能的逻辑不一致风险。默认值为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| copyFontDefinition | boolean | 要设置的值 |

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

