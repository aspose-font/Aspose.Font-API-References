---
title: "PDFType1EmbeddedFontDefinition"
second_title: "Aspose.Font for Java API 参考"
description: 
type: docs
weight: 77
url: /zh/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | 获取文件定义集合。 |
| [getFontName()](#getFontName--) | 返回字体名称。 |
| [getFontNames()](#getFontNames--) | 获取字体名称作为 MultiLanguageString。 |
| [getFontType()](#getFontType--) | 获取字体类型。 |
| [getLength1()](#getLength1--) | 嵌入式字体流字典中附加条目的 Length1 参数。 |
| [getLength2()](#getLength2--) | 嵌入式字体流字典中附加条目的 Length2 参数。 |
| [getLength3()](#getLength3--) | 嵌入式字体流字典中附加条目的 Length3 参数。 |
| [getPostscriptName()](#getPostscriptName--) | 获取 PostScript 字体名称。 |
| [getPostscriptNames()](#getPostscriptNames--) | 获取 PostScript 字体名称作为 MultiLanguageString。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | 返回用于字体流源和字体类型的 FontDefinition。 |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | 返回用于字体文件和字体类型的 FontDefinition。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | 流源 |
| length1 | int | 嵌入式字体流字典中附加条目中的 Length1 参数 |
| length2 | int | 嵌入式字体流字典中附加条目中的 Length2 参数 |
| length3 | int | 嵌入式字体流字典中附加条目中的 Length3 参数 |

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
### getFileDefinitions() {#getFileDefinitions--}
```
public FontFileDefinition[] getFileDefinitions()
```


获取文件定义集合。

**Returns:**
com.aspose.font.FontFileDefinition[] - 文件定义集合。
### getFontName() {#getFontName--}
```
public String getFontName()
```


返回字体名称。

**Returns:**
java.lang.String - 字体名称。
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


获取字体名称作为 MultiLanguageString。

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


获取字体类型。

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


嵌入式字体流字典中附加条目中的 Length1 参数。该长度（字节）指的是在使用流的 Filter 条目指定的过滤器（如果有）解码后，Type 1 字体程序的明文部分或整个 TrueType 字体程序的字节数。

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


嵌入式字体流字典中附加条目中的 Length2 参数。该长度（字节）指的是在使用流的 Filter 条目指定的过滤器解码后，Type 1 字体程序的加密部分的字节数。

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


嵌入式字体流字典中附加条目中的 Length3 参数。该长度（字节）指的是在使用流的 Filter 条目指定的过滤器解码后，Type 1 字体程序的固定内容部分的字节数。如果 Length3 为 0，则表示 FontFile 字体程序中未包含 512 个零和 cleartomark，符合规范的阅读器应当添加它们。

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


获取 PostScript 字体名称。

**Returns:**
java.lang.String - Postscript 字体名称。
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


获取 PostScript 字体名称作为 MultiLanguageString。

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


返回用于字体流源和字体类型的 FontDefinition。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | 字体流源。 |
| fontType | [FontType](../../com.aspose.font/fonttype) | 字体类型。 |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


返回用于字体文件和字体类型的 FontDefinition。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | 字体文件名。 |
| fontType | [FontType](../../com.aspose.font/fonttype) | 字体类型。 |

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

