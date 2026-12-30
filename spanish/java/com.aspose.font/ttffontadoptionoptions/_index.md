---
title: "TtfFontAdoptionOptions"
second_title: "Referencia de API de Aspose.Font para Java"
description: "Define una forma de crear fuentes"
type: docs
weight: 103
url: /es/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

Define una forma de crear fuentes
## Constructores

| Constructor | Descripción |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | Crea un nuevo objeto de adopción de fuente |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | Crea un nuevo objeto de adopción de fuente |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | Crea un nuevo objeto de adopción de fuente |
## Métodos

| Método | Descripción |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | Establece una opción para adoptar estructuras de hinting comunes durante la creación de una nueva fuente |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | Cuando está habilitado, especifica que el objeto FontDefinition debe copiarse de la fuente original. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | Cuando está habilitado, especifica que el objeto FontDefinition debe copiarse de la fuente original. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


Crea un nuevo objeto de adopción de fuente

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


Crea un nuevo objeto de adopción de fuente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| adoptHinting | boolean | declara el comportamiento para el caso en que las estructuras de hinting comunes puedan adoptarse durante la creación de una nueva fuente, si es verdadero - las estructuras de hinting comunes deben adoptarse |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


Crea un nuevo objeto de adopción de fuente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| adoptHinting | boolean | declara el comportamiento para el caso en que las estructuras de hinting comunes puedan adoptarse durante la creación de una nueva fuente, si es verdadero - las estructuras de hinting comunes deben adoptarse. |
| copyFontDefinition | boolean | Especifica copiar el objeto FontDefinition de la fuente original. |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


Establece una opción para adoptar estructuras de hinting comunes durante la creación de una nueva fuente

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


Cuando está habilitado, especifica que el objeto FontDefinition debe copiarse de la fuente original. Por defecto, el objeto FontDefinition no se copia al crear una nueva fuente TrueType a partir del original, ya que la fuente recién creada no es una copia 100 % del original, lo que puede generar una inconsistencia lógica cuando las fuentes no son idénticas, pero sus objetos FontDefinition sí lo son. Sin embargo, en muchos escenarios de creación de fuentes es necesario almacenar la información de FontDefinition de la fuente original y esta bandera proporciona esa capacidad. Al activarla, aceptas el riesgo de la posible inconsistencia lógica descrita anteriormente. False por defecto.

**Returns:**
boolean - verdadero si la copia de la definición de fuente está habilitada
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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


Cuando está habilitado, especifica que el objeto FontDefinition debe copiarse de la fuente original. Por defecto, el objeto FontDefinition no se copia al crear una nueva fuente TrueType a partir del original, ya que la fuente recién creada no es una copia 100 % del original, lo que puede generar una inconsistencia lógica cuando las fuentes no son idénticas, pero sus objetos FontDefinition sí lo son. Sin embargo, en muchos escenarios de creación de fuentes es necesario almacenar la información de FontDefinition de la fuente original y esta bandera proporciona esa capacidad. Al activarla, aceptas el riesgo de la posible inconsistencia lógica descrita anteriormente. False por defecto.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| copyFontDefinition | boolean | el valor a establecer |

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

