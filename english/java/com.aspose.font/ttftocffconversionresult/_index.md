---
title: TtfToCffConversionResult
second_title: Aspose.Font for Java API Reference
description: Represents the result of converting a TrueType font to CFF format.
type: docs
weight: 122
url: /java/com.aspose.font/ttftocffconversionresult/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontConversionResult](../../com.aspose.font/fontconversionresult)
```
public class TtfToCffConversionResult extends FontConversionResult
```

Represents the result of converting a TrueType font to CFF format.

Contains the converted CFF font and additional information specific to the TrueType-to-CFF conversion.
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCodeToCidMap()](#getCodeToCidMap--) | Gets a mapping between character codes of the source TrueType font and CIDs of the converted CID-keyed CFF font. |
| [getFont()](#getFont--) | Gets the font produced by the conversion operation. |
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
| Parameter | Type | Description |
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


Gets a mapping between character codes of the source TrueType font and CIDs of the converted CID-keyed CFF font.

The mapping is available when the font is converted to a CID-keyed CFF font.

**Returns:**
java.util.Map<java.lang.Long,java.lang.Long>
### getFont() {#getFont--}
```
public Font getFont()
```


Gets the font produced by the conversion operation.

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

