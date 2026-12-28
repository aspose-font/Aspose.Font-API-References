---
title: "PDFType1EmbeddedFontDefinition"
second_title: "Referencia de API de Aspose.Font para Java"
description: 
type: docs
weight: 77
url: /es/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## Constructores

| Constructor | Descripción |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## Métodos

| Método | Descripción |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | Obtiene la colección de definiciones de archivo. |
| [getFontName()](#getFontName--) | Devuelve el nombre de la fuente. |
| [getFontNames()](#getFontNames--) | Obtiene los nombres de la fuente como un MultiLanguageString. |
| [getFontType()](#getFontType--) | Obtiene el tipo de fuente. |
| [getLength1()](#getLength1--) | Parámetro Length1 de entradas adicionales en un diccionario de flujo de fuente incrustada. |
| [getLength2()](#getLength2--) | Parámetro Length2 de entradas adicionales en un diccionario de flujo de fuente incrustada. |
| [getLength3()](#getLength3--) | Parámetro Length3 de entradas adicionales en un diccionario de flujo de fuente incrustada. |
| [getPostscriptName()](#getPostscriptName--) | Obtiene el nombre de la fuente PostScript. |
| [getPostscriptNames()](#getPostscriptNames--) | Obtiene los nombres de la fuente PostScript como un MultiLanguageString. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | Devuelve FontDefinition para la fuente del flujo y el tipo de fuente. |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | Devuelve FontDefinition para el archivo de fuente y el tipo de fuente. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | fuente del flujo |
| length1 | int | Parámetro Length1 de entradas adicionales en un diccionario de flujo de fuente incrustada |
| length2 | int | Parámetro Length2 de entradas adicionales en un diccionario de flujo de fuente incrustada |
| length3 | int | Parámetro Length3 de entradas adicionales en un diccionario de flujo de fuente incrustada |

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


Obtiene la colección de definiciones de archivo.

**Returns:**
com.aspose.font.FontFileDefinition[] - Colección de definiciones de archivo.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Devuelve el nombre de la fuente.

**Returns:**
java.lang.String - Nombre de la fuente.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Obtiene los nombres de la fuente como un MultiLanguageString.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Obtiene el tipo de fuente.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


Parámetro Length1 de entradas adicionales en un diccionario de flujo de fuente incrustada. La longitud en bytes de la porción de texto claro del programa de fuente Type 1, o del programa de fuente TrueType completo, después de haber sido decodificado usando los filtros especificados por la entrada Filter del flujo, si los hay.

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


Parámetro Length2 de entradas adicionales en un diccionario de flujo de fuente incrustada. La longitud en bytes de la porción cifrada del programa de fuente Type 1 después de haber sido decodificado usando los filtros especificados por la entrada Filter del flujo.

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


Parámetro Length3 de entradas adicionales en un diccionario de flujo de fuente incrustada. La longitud en bytes de la porción de contenido fijo del programa de fuente Type 1 después de haber sido decodificado usando los filtros especificados por la entrada Filter del flujo. Si Length3 es 0, indica que los 512 ceros y cleartomark no se han incluido en el programa de fuente FontFile y deberán ser añadidos por el lector compatible.

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


Obtiene el nombre de la fuente PostScript.

**Returns:**
java.lang.String - Nombre de fuente Postscript.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Obtiene los nombres de la fuente PostScript como un MultiLanguageString.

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


Devuelve FontDefinition para la fuente del flujo y el tipo de fuente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | Origen del flujo de fuente. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de fuente. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


Devuelve FontDefinition para el archivo de fuente y el tipo de fuente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fileName | java.lang.String | Nombre de archivo de fuente. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de fuente. |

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

