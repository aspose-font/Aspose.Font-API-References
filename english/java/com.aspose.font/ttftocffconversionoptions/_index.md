---
title: TtfToCffConversionOptions
second_title: Aspose.Font for Java API Reference
description: Represents options for converting a TrueType font to CFF format.
type: docs
weight: 121
url: /java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

Represents options for converting a TrueType font to CFF format.
## Constructors

| Constructor | Description |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | Returns the name of the CFF font created when converting a TrueType font to CFF. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | Shows whether to generate a CID-keyed CFF font when converting a TrueType font to CFF. |
| [getOrdering()](#getOrdering--) | Returns the Ordering component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. |
| [getRegistry()](#getRegistry--) | Returns the Registry component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. |
| [getSupplement()](#getSupplement--) | Returns the Supplement component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | Returns strategy that used for updating strings in the CFF String INDEX structure when converting font from TTF to CFF format. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | Specifies the name of the CFF font created when converting a TrueType font to CFF. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | Specifies whether to generate a CID-keyed CFF font when converting a TrueType font to CFF. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | Specifies the Ordering component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | Specifies the Registry component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. |
| [setSupplement(int value)](#setSupplement-int-) | Specifies the Supplement component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | Specifies strategy that used for updating strings in the CFF String INDEX structure when converting font from TTF to CFF format. |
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
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


Returns the name of the CFF font created when converting a TrueType font to CFF. If empty, the name of the original TrueType font is used.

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


Shows whether to generate a CID-keyed CFF font when converting a TrueType font to CFF. If  true , a CID-keyed CFF font is generated, allowing up to 65,535 glyphs from the original TrueType font to be preserved, but without encoding information. If  false , a regular CFF font is generated, allowing encoding information to be preserved, but limiting the number of encoded glyphs to 255. The default value is true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


Returns the Ordering component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() is  true . The default value is "Identity".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


Returns the Registry component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() is  true . The default value is "Adobe".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


Returns the Supplement component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() is  true . The default value is 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


Returns strategy that used for updating strings in the CFF String INDEX structure when converting font from TTF to CFF format. The [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates) option is used by default.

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


Specifies the name of the CFF font created when converting a TrueType font to CFF. If empty, the name of the original TrueType font is used.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


Specifies whether to generate a CID-keyed CFF font when converting a TrueType font to CFF. If  true , a CID-keyed CFF font is generated, allowing up to 65,535 glyphs from the original TrueType font to be preserved, but without encoding information. If  false , a regular CFF font is generated, allowing encoding information to be preserved, but limiting the number of encoded glyphs to 255. The default value is true.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


Specifies the Ordering component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() is  true . The default value is "Identity".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


Specifies the Registry component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() is  true . The default value is "Adobe".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


Specifies the Supplement component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() is  true . The default value is 0.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


Specifies strategy that used for updating strings in the CFF String INDEX structure when converting font from TTF to CFF format.

**Parameters:**
| Parameter | Type | Description |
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
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

