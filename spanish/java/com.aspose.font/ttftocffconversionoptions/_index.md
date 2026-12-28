---
title: "TtfToCffConversionOptions"
second_title: "Referencia de API de Aspose.Font para Java"
description: "Representa opciones para convertir una fuente TrueType a formato CFF."
type: docs
weight: 121
url: /es/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

Representa opciones para convertir una fuente TrueType a formato CFF.
## Constructores

| Constructor | Descripción |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## Métodos

| Método | Descripción |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | Devuelve el nombre de la fuente CFF creada al convertir una fuente TrueType a CFF. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | Muestra si se debe generar una fuente CFF con clave CID al convertir una fuente TrueType a CFF. |
| [getOrdering()](#getOrdering--) | Devuelve el componente Ordering del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. |
| [getRegistry()](#getRegistry--) | Devuelve el componente Registry del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. |
| [getSupplement()](#getSupplement--) | Devuelve el componente Supplement del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | Devuelve la estrategia utilizada para actualizar cadenas en la estructura CFF String INDEX al convertir la fuente de formato TTF a CFF. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | Especifica el nombre de la fuente CFF creada al convertir una fuente TrueType a CFF. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | Especifica si se debe generar una fuente CFF con clave CID al convertir una fuente TrueType a CFF. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | Especifica el componente Ordering del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | Especifica el componente Registry del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generado. |
| [setSupplement(int value)](#setSupplement-int-) | Especifica el componente Supplement del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generado. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | Especifica la estrategia que se usa para actualizar cadenas en la estructura CFF String INDEX al convertir la fuente de TTF a formato CFF. |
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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


Devuelve el nombre de la fuente CFF creada al convertir una fuente TrueType a CFF. Si está vacío, se usa el nombre de la fuente TrueType original.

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


Muestra si generar una fuente CFF con CID al convertir una fuente TrueType a CFF. Si  true , se genera una fuente CFF con CID, permitiendo conservar hasta 65,535 glifos de la fuente TrueType original, pero sin información de codificación. Si  false , se genera una fuente CFF regular, permitiendo conservar la información de codificación, pero limitando el número de glifos codificados a 255. El valor predeterminado es true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


Devuelve el componente Ordering del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generado. Este valor se usa solo cuando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() es  true . El valor predeterminado es "Identity".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


Devuelve el componente Registry del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generado. Este valor se usa solo cuando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() es  true . El valor predeterminado es "Adobe".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


Devuelve el componente Supplement del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generado. Este valor se usa solo cuando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() es  true . El valor predeterminado es 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


Devuelve la estrategia que se usa para actualizar cadenas en la estructura CFF String INDEX al convertir la fuente de TTF a formato CFF. La opción [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates) se usa por defecto.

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


Especifica el nombre de la fuente CFF creada al convertir una fuente TrueType a CFF. Si está vacío, se usa el nombre de la fuente TrueType original.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


Especifica si generar una fuente CFF con CID al convertir una fuente TrueType a CFF. Si  true , se genera una fuente CFF con CID, permitiendo conservar hasta 65,535 glifos de la fuente TrueType original, pero sin información de codificación. Si  false , se genera una fuente CFF regular, permitiendo conservar la información de codificación, pero limitando el número de glifos codificados a 255. El valor predeterminado es true.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


Especifica el componente Ordering del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generado. Este valor se usa solo cuando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() es  true . El valor predeterminado es "Identity".

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


Especifica el componente Registry del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generado. Este valor se usa solo cuando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() es  true . El valor predeterminado es "Adobe".

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


Especifica el componente Supplement del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generado. Este valor se usa solo cuando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() es  true . El valor predeterminado es 0.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


Especifica la estrategia que se usa para actualizar cadenas en la estructura CFF String INDEX al convertir la fuente de TTF a formato CFF.

**Parameters:**
| Parámetro | Tipo | Descripción |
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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

