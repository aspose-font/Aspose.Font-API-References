---
title: "TtfToCffConversionOptions"
second_title: "Aspose.Font Java için API Referansı"
description: "TrueType yazı tipini CFF formatına dönüştürme seçeneklerini temsil eder."
type: docs
weight: 121
url: /tr/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

TrueType yazı tipini CFF formatına dönüştürme seçeneklerini temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | TrueType yazı tipini CFF'ye dönüştürürken oluşturulan CFF yazı tipinin adını döndürür. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | TrueType yazı tipini CFF'ye dönüştürürken CID-keyed bir CFF yazı tipinin oluşturulup oluşturulmayacağını gösterir. |
| [getOrdering()](#getOrdering--) | Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Ordering bileşenini döndürür. |
| [getRegistry()](#getRegistry--) | Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Registry bileşenini döndürür. |
| [getSupplement()](#getSupplement--) | Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Supplement bileşenini döndürür. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | Yazı tipini TTF'den CFF formatına dönüştürürken CFF String INDEX yapısındaki dizeleri güncellemek için kullanılan stratejiyi döndürür. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | TrueType yazı tipini CFF'ye dönüştürürken oluşturulan CFF yazı tipinin adını belirtir. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | TrueType yazı tipini CFF'ye dönüştürürken CID-keyed CFF yazı tipinin oluşturulup oluşturulmayacağını belirtir. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Ordering bileşenini belirtir. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Registry bileşenini belirtir. |
| [setSupplement(int value)](#setSupplement-int-) | Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Supplement bileşenini belirtir. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | Yazı tipini TTF'den CFF formatına dönüştürürken CFF String INDEX yapısındaki dizeleri güncellemek için kullanılan stratejiyi belirtir. |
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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


TrueType yazı tipini CFF'ye dönüştürürken oluşturulan CFF yazı tipinin adını döndürür. Boş ise, orijinal TrueType yazı tipinin adı kullanılır.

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


TrueType yazı tipini CFF'ye dönüştürürken CID-keyed CFF yazı tipinin oluşturulup oluşturulmayacağını gösterir. Eğer true ise, CID-keyed CFF yazı tipi oluşturulur ve orijinal TrueType yazı tipinden en fazla 65,535 glif korunabilir, ancak kodlama bilgisi olmadan. Eğer false ise, normal bir CFF yazı tipi oluşturulur ve kodlama bilgisi korunur, ancak kodlanmış glif sayısı 255 ile sınırlıdır. Varsayılan değer true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Ordering bileşenini döndürür. Bu değer yalnızca \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true olduğunda kullanılır. Varsayılan değer "Identity".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Registry bileşenini döndürür. Bu değer yalnızca \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true olduğunda kullanılır. Varsayılan değer "Adobe".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Supplement bileşenini döndürür. Bu değer yalnızca \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true olduğunda kullanılır. Varsayılan değer 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


Yazı tipini TTF'den CFF formatına dönüştürürken CFF String INDEX yapısındaki dizeleri güncellemek için kullanılan stratejiyi döndürür. [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates) seçeneği varsayılan olarak kullanılır.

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


TrueType yazı tipini CFF'ye dönüştürürken oluşturulan CFF yazı tipinin adını belirtir. Boş ise, orijinal TrueType yazı tipinin adı kullanılır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


TrueType yazı tipini CFF'ye dönüştürürken CID-keyed CFF yazı tipinin oluşturulup oluşturulmayacağını belirtir. Eğer true ise, CID-keyed CFF yazı tipi oluşturulur ve orijinal TrueType yazı tipinden en fazla 65,535 glif korunabilir, ancak kodlama bilgisi olmadan. Eğer false ise, normal bir CFF yazı tipi oluşturulur ve kodlama bilgisi korunur, ancak kodlanmış glif sayısı 255 ile sınırlıdır. Varsayılan değer true.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Ordering bileşenini belirtir. Bu değer yalnızca \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true olduğunda kullanılır. Varsayılan değer "Identity".

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


Oluşturulan CID-keyed CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Registry bileşenini belirtir. Bu değer yalnızca \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true olduğunda kullanılır. Varsayılan değer "Adobe".

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


Oluşturulan CID-keyed CFF yazı tipine ait ROS (Registry, Ordering, Supplement) operatörünün Supplement bileşenini belirtir. Bu değer yalnızca \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true olduğunda kullanılır. Varsayılan değer 0'dır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


Yazı tipini TTF'den CFF formatına dönüştürürken CFF String INDEX yapısındaki dizeleri güncellemek için kullanılan stratejiyi belirtir.

**Parameters:**
| Parametre | Tür | Açıklama |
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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

