---
title: TtfFontAdoptionOptions
second_title: Aspose.Font for Java API Reference
description: Defines a way to create fonts
type: docs
weight: 103
url: /java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

Defines a way to create fonts
## Constructors

| Constructor | Description |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | Creates new font adoption object |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | Creates new font adoption object |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | Creates new font adoption object |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | Sets an option to adopt common hinting structures during new font creation |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | When enabled, specifies that the FontDefinition object should be copied from source font. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | When enabled, specifies that the FontDefinition object should be copied from source font. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


Creates new font adoption object

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


Creates new font adoption object

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| adoptHinting | boolean | declares behaviour for case when common hinting structures may be adopted during new font creation, if true - common hinting structures must be adopted |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


Creates new font adoption object

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| adoptHinting | boolean | declares behaviour for case when common hinting structures may be adopted during new font creation, if true - common hinting structures must be adopted. |
| copyFontDefinition | boolean | Specifies to copy FontDefinition object from original font. |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


Sets an option to adopt common hinting structures during new font creation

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


When enabled, specifies that the FontDefinition object should be copied from source font. By default, FontDefinition object is not copied when creating new TrueType font from original, cause the newly created created font is not 100% copy of original one, so it may be a logical inconsistency, when the fonts are not identical, but their FontDefinition objects are. However in many font creation scenarios it's necessary to store FontDefinition information from the source font and this flag provides that capability. By setting it, you accept the risk of the possible logical inconsistency described above. False by default.

**Returns:**
boolean - true if font definition copying is enabled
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
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


When enabled, specifies that the FontDefinition object should be copied from source font. By default, FontDefinition object is not copied when creating new TrueType font from original, cause the newly created created font is not 100% copy of original one, so it may be a logical inconsistency, when the fonts are not identical, but their FontDefinition objects are. However in many font creation scenarios it's necessary to store FontDefinition information from the source font and this flag provides that capability. By setting it, you accept the risk of the possible logical inconsistency described above. False by default.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| copyFontDefinition | boolean | the value to set |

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

