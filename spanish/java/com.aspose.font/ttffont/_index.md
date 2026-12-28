---
title: "TtfFont"
second_title: "Referencia de API de Aspose.Font para Java"
description: "Representa la fuente TrueType TTF."
type: docs
weight: 102
url: /es/java/com.aspose.font/ttffont/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.Font](../../com.aspose.font/font)
```
public class TtfFont extends Font
```

Representa la fuente TrueType (TTF).
## Métodos

| Método | Descripción |
| --- | --- |
| [convert(FontType fontType)](#convert-com.aspose.font.FontType-) | Convierte la Font a otro formato. |
| [convert(FontType fontType, ConversionOptions options)](#convert-com.aspose.font.FontType-com.aspose.font.ConversionOptions-) | Convierte la fuente a otro formato usando las opciones de conversión especificadas. |
| [convert(FontType fontType, Collection<Integer> limitingCharacterSet)](#convert-com.aspose.font.FontType-java.util.Collection-java.lang.Integer--) | Convierte la Font a otro formato con un conjunto de caracteres limitado |
| [convert(FontType fontType, Collection<Integer> limitingCharacterSet, ConversionOptions options)](#convert-com.aspose.font.FontType-java.util.Collection-java.lang.Integer--com.aspose.font.ConversionOptions-) | Convierte la fuente a otro formato con un conjunto de caracteres limitado usando las opciones de conversión especificadas. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllGlyphIds()](#getAllGlyphIds--) | Devuelve una matriz de todos los IDs de glifos disponibles en la Font. |
| [getCffFont()](#getCffFont--) | Obtiene la Font CFF si está presente. |
| [getClass()](#getClass--) |  |
| [getEncoding()](#getEncoding--) | Obtiene la codificación de la Font. |
| [getFontDefinition()](#getFontDefinition--) | Obtiene la definición de la Font. |
| [getFontFamily()](#getFontFamily--) | Obtiene la familia de la Font. |
| [getFontName()](#getFontName--) | Obtiene el nombre de la cara de la Font. |
| [getFontNames()](#getFontNames--) | Obtiene los nombres de la Font. |
| [getFontSaver()](#getFontSaver--) | Obtiene la funcionalidad de guardado de la Font. |
| [getFontStyle()](#getFontStyle--) | Obtiene el estilo de la fuente. |
| [getFontType()](#getFontType--) | Obtiene el tipo de fuente. |
| [getGlyphAccessor()](#getGlyphAccessor--) | Accesor de glifos de fuente. |
| [getGlyphById(GlyphId id)](#getGlyphById-com.aspose.font.GlyphId-) | Devuelve el glifo por ID de glifo. |
| [getGlyphById(String glyphName)](#getGlyphById-java.lang.String-) | Devuelve el glifo por nombre de glifo. |
| [getGlyphById(long id)](#getGlyphById-long-) | Devuelve el glifo por ID de glifo. |
| [getGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)](#getGlyphComponentsById-com.aspose.font.GlyphId-com.aspose.font.GlyphIdList-) | Obtiene un glifo por el identificador de glifo proporcionado y llena la lista de identificadores de glifos proporcionada con los componentes de este glifo. |
| [getGlyphComponentsById(String glyphName, GlyphIdList componentsToPopulate)](#getGlyphComponentsById-java.lang.String-com.aspose.font.GlyphIdList-) | Obtiene un glifo por el nombre de glifo proporcionado y llena la lista de identificadores de glifos proporcionada con los componentes de este glifo. |
| [getGlyphComponentsById(long id, GlyphIdList componentsToPopulate)](#getGlyphComponentsById-long-com.aspose.font.GlyphIdList-) | Obtiene un glifo por el índice de glifo proporcionado y llena la lista de identificadores de glifos proporcionada con los componentes de este glifo. |
| [getGlyphIdType()](#getGlyphIdType--) | Obtiene la especificación del tipo de ID de glifo. |
| [getGlyphsForText(String text)](#getGlyphsForText-java.lang.String-) | Obtiene la representación de glifos para el texto. |
| [getMetrics()](#getMetrics--) | Obtiene métricas de la fuente. |
| [getNumGlyphs()](#getNumGlyphs--) | Obtiene el número de glifos en la fuente. |
| [getPostscriptNames()](#getPostscriptNames--) | Obtiene los nombres de fuentes Postscript. |
| [getStyle()](#getStyle--) | Obtiene el estilo de la fuente. |
| [getTtfTables()](#getTtfTables--) | Obtiene tablas TTF. |
| [hashCode()](#hashCode--) |  |
| [isSymbolic()](#isSymbolic--) | Devuelve true si la fuente es simbólica. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(FontDefinition fontDefinition)](#open-com.aspose.font.FontDefinition-) | Abre una fuente usando el objeto FontDefinition. |
| [open(FontType fontType, byte[] fontData)](#open-com.aspose.font.FontType-byte---) | Abre una fuente usando el tipo de fuente y el arreglo de bytes de datos de la fuente. |
| [open(FontType fontType, StreamSource fontStreamSource)](#open-com.aspose.font.FontType-com.aspose.font.StreamSource-) | Abre una fuente usando el tipo de fuente y la fuente de flujo. |
| [open(FontType fontType, String fileName)](#open-com.aspose.font.FontType-java.lang.String-) | Abre una fuente usando el tipo de fuente y el nombre del archivo de fuente. |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Guarda la fuente en el formato original. |
| [save(String fileName)](#save-java.lang.String-) | Guarda la fuente en el formato original. |
| [saveToFormat(OutputStream stream, FontSavingFormats outFormat)](#saveToFormat-java.io.OutputStream-com.aspose.font.FontSavingFormats-) | Guarda la fuente en el formato especificado. |
| [setFontFamily(String value)](#setFontFamily-java.lang.String-) | Establece la familia de la fuente. |
| [setFontName(String value)](#setFontName-java.lang.String-) | Establece el nombre de la cara de la fuente. |
| [setStyle(String value)](#setStyle-java.lang.String-) | Establece el estilo de la fuente. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### convert(FontType fontType) {#convert-com.aspose.font.FontType-}
```
public Font convert(FontType fontType)
```


Convierte la fuente a otro formato. Nota: ahora solo se admiten los tipos de fuente TTF y CFF.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de formato de fuente al que convertir. |

**Returns:**
[Font](../../com.aspose.font/font) - Font converted into new format.
### convert(FontType fontType, ConversionOptions options) {#convert-com.aspose.font.FontType-com.aspose.font.ConversionOptions-}
```
public FontConversionResult convert(FontType fontType, ConversionOptions options)
```


Convierte la fuente a otro formato usando las opciones de conversión especificadas.

Nota: los tipos de fuente TTF y CFF ahora son los únicos compatibles.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de formato de fuente al que convertir. |
| options | [ConversionOptions](../../com.aspose.font/conversionoptions) | Opciones que controlan el proceso de conversión. |

**Returns:**
[FontConversionResult](../../com.aspose.font/fontconversionresult) - A conversion result containing the converted font and additional conversion-specific information, if available.
### convert(FontType fontType, Collection<Integer> limitingCharacterSet) {#convert-com.aspose.font.FontType-java.util.Collection-java.lang.Integer--}
```
public Font convert(FontType fontType, Collection<Integer> limitingCharacterSet)
```


Convierte la Font a otro formato con un conjunto de caracteres limitado

Nota: los tipos de fuente TTF y CFF ahora son los únicos compatibles.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de formato de fuente al que convertir. |
| limitingCharacterSet | java.util.Collection<java.lang.Integer> | Una colección de códigos de caracteres que determina qué glifos se incluyen en la fuente resultante. Pase null para convertir la fuente sin restringir el conjunto de glifos. |

**Returns:**
[Font](../../com.aspose.font/font) - Font converted into new format.
### convert(FontType fontType, Collection<Integer> limitingCharacterSet, ConversionOptions options) {#convert-com.aspose.font.FontType-java.util.Collection-java.lang.Integer--com.aspose.font.ConversionOptions-}
```
public FontConversionResult convert(FontType fontType, Collection<Integer> limitingCharacterSet, ConversionOptions options)
```


Convierte la fuente a otro formato con un conjunto de caracteres limitado usando las opciones de conversión especificadas.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de formato de fuente al que convertir. |
| limitingCharacterSet | java.util.Collection<java.lang.Integer> | Una colección de códigos de caracteres que determina qué glifos se incluyen en la fuente resultante. Pase null para convertir la fuente sin restringir el conjunto de glifos. |
| options | [ConversionOptions](../../com.aspose.font/conversionoptions) | Opciones que controlan el proceso de conversión. |

**Returns:**
[FontConversionResult](../../com.aspose.font/fontconversionresult) - A conversion result containing the converted font and additional conversion-specific information, if available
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
### getAllGlyphIds() {#getAllGlyphIds--}
```
public GlyphId[] getAllGlyphIds()
```


Devuelve una matriz de todos los ids de glifos, disponibles en la Fuente. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una Fuente TTF puede ser una instancia de la clase ( GlyphStringId ) o de la clase ( GlyphUInt32Id ). La dirección de glifos por nombre (string) es compatible con fuentes TTF mediante el mapeo de la tabla Post. En caso de una Fuente CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre.

**Returns:**
com.aspose.font.GlyphId[] - Identificadores de glifos.
### getCffFont() {#getCffFont--}
```
public Font getCffFont()
```


Obtiene la Font CFF si está presente.

**Returns:**
[Font](../../com.aspose.font/font) - CFF Font.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getEncoding() {#getEncoding--}
```
public IFontEncoding getEncoding()
```


Obtiene la codificación de la Font.

**Returns:**
[IFontEncoding](../../com.aspose.font/ifontencoding) - Font encoding.
### getFontDefinition() {#getFontDefinition--}
```
public FontDefinition getFontDefinition()
```


Obtiene la definición de la Font.

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - Font definition.
### getFontFamily() {#getFontFamily--}
```
public String getFontFamily()
```


Obtiene la familia de la Font.

**Returns:**
java.lang.String - Familia de fuente.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Obtiene el nombre de la cara de la Font.

**Returns:**
java.lang.String - Nombre de la cara de fuente.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Obtiene los nombres de la Font.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names
### getFontSaver() {#getFontSaver--}
```
public IFontSaver getFontSaver()
```


Obtiene la funcionalidad de guardado de la Font.

**Returns:**
[IFontSaver](../../com.aspose.font/ifontsaver) - Font save functionality.
### getFontStyle() {#getFontStyle--}
```
public int getFontStyle()
```


Obtiene el estilo de la fuente. Este es un valor calculado y representado en un tipo generalizado.

**Returns:**
int - Estilo de fuente. Normalmente, una combinación de valores de bandera constante de la clase FontStyle o 0.
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Obtiene el tipo de fuente. Devuelve el valor FontType.TTF.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getGlyphAccessor() {#getGlyphAccessor--}
```
public IGlyphAccessor getGlyphAccessor()
```


Accesor de glifos de fuente. Recupera glifos e identificadores de glifos.

**Returns:**
[IGlyphAccessor](../../com.aspose.font/iglyphaccessor) - Font glyph accessor.
### getGlyphById(GlyphId id) {#getGlyphById-com.aspose.font.GlyphId-}
```
public Glyph getGlyphById(GlyphId id)
```


Devuelve el glifo por su id. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una Fuente TTF puede ser una instancia de la clase ( GlyphStringId ) o de la clase ( GlyphUInt32Id ). La dirección de glifos por nombre (string) es compatible con fuentes TTF mediante el mapeo de la tabla Post. En caso de una Fuente CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | [GlyphId](../../com.aspose.font/glyphid) |  |

**Returns:**
[Glyph](../../com.aspose.font/glyph)
### getGlyphById(String glyphName) {#getGlyphById-java.lang.String-}
```
public Glyph getGlyphById(String glyphName)
```


Devuelve el glifo por su nombre. La dirección de glifos por nombre (string) es compatible con fuentes TTF mediante el mapeo de la tabla Post. En caso de una Fuente CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphName | java.lang.String | Identificador de cadena de glifo. |

**Returns:**
[Glyph](../../com.aspose.font/glyph) - Glyph.
### getGlyphById(long id) {#getGlyphById-long-}
```
public Glyph getGlyphById(long id)
```


Devuelve el glifo por ID de glifo.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | long | Índice de glifo. |

**Returns:**
[Glyph](../../com.aspose.font/glyph) - Glyph.
### getGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate) {#getGlyphComponentsById-com.aspose.font.GlyphId-com.aspose.font.GlyphIdList-}
```
public void getGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```


Obtiene un glifo por el identificador de glifo proporcionado y llena la lista de identificadores de glifos pasada con los componentes de este glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una Fuente TTF puede ser una instancia de la clase ( GlyphStringId ) o de la clase ( GlyphUInt32Id ). La dirección de glifos por nombre (string) es compatible con fuentes TTF mediante el mapeo de la tabla Post. En caso de una Fuente CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre.

--------------------

Se debe pasar una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | [GlyphId](../../com.aspose.font/glyphid) | Id de glifo. |
| componentsToPopulate | [GlyphIdList](../../com.aspose.font/glyphidlist) | Lista de identificadores de glifos para llenar. |

### getGlyphComponentsById(String glyphName, GlyphIdList componentsToPopulate) {#getGlyphComponentsById-java.lang.String-com.aspose.font.GlyphIdList-}
```
public void getGlyphComponentsById(String glyphName, GlyphIdList componentsToPopulate)
```


Obtiene un glifo por el nombre de glifo proporcionado y llena la lista de identificadores de glifos proporcionada con los componentes de este glifo.

--------------------

Se debe pasar una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphName | java.lang.String | Nombre del glifo. |
| componentsToPopulate | [GlyphIdList](../../com.aspose.font/glyphidlist) | Lista de identificadores de glifos para llenar. |

### getGlyphComponentsById(long id, GlyphIdList componentsToPopulate) {#getGlyphComponentsById-long-com.aspose.font.GlyphIdList-}
```
public void getGlyphComponentsById(long id, GlyphIdList componentsToPopulate)
```


Obtiene un glifo por el índice de glifo proporcionado y llena la lista de identificadores de glifos proporcionada con los componentes de este glifo.

--------------------

Se debe pasar una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | long | Índice de glifo. |
| componentsToPopulate | [GlyphIdList](../../com.aspose.font/glyphidlist) | Lista de identificadores de glifos para llenar. |

### getGlyphIdType() {#getGlyphIdType--}
```
public GlyphIdType getGlyphIdType()
```


Obtiene la especificación del tipo de ID de glifo.

**Returns:**
[GlyphIdType](../../com.aspose.font/glyphidtype) - Glyph id type specification.
### getGlyphsForText(String text) {#getGlyphsForText-java.lang.String-}
```
public GlyphId[] getGlyphsForText(String text)
```


Obtiene la representación de glifos para el texto.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | java.lang.String | Texto de entrada. |

**Returns:**
com.aspose.font.GlyphId[] - matriz de GlyphId.
### getMetrics() {#getMetrics--}
```
public IFontMetrics getMetrics()
```


Obtiene métricas de la fuente.

**Returns:**
[IFontMetrics](../../com.aspose.font/ifontmetrics) - Font metrics.
### getNumGlyphs() {#getNumGlyphs--}
```
public int getNumGlyphs()
```


Obtiene el número de glifos en la fuente.

**Returns:**
int - Número de glifos en la fuente.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Obtiene los nombres de fuentes Postscript.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Postscript font names.
### getStyle() {#getStyle--}
```
public String getStyle()
```


Obtiene el estilo de la fuente. Este es un valor de cadena sin procesar proporcionado por el archivo de fuente.

**Returns:**
java.lang.String - estilo de la fuente.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Obtiene tablas TTF.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - TTF tables.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isSymbolic() {#isSymbolic--}
```
public boolean isSymbolic()
```


Devuelve true si la fuente es simbólica.

**Returns:**
boolean - Verdadero en caso de que la fuente sea simbólica.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### open(FontDefinition fontDefinition) {#open-com.aspose.font.FontDefinition-}
```
public static Font open(FontDefinition fontDefinition)
```


Abre una fuente usando el objeto FontDefinition.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontDefinition | [FontDefinition](../../com.aspose.font/fontdefinition) | Objeto de definición de fuente. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, byte[] fontData) {#open-com.aspose.font.FontType-byte---}
```
public static Font open(FontType fontType, byte[] fontData)
```


Abre una fuente usando el tipo de fuente y el arreglo de bytes de datos de la fuente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de fuente. |
| fontData | byte[] | Matriz de bytes para cargar la fuente desde. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, StreamSource fontStreamSource) {#open-com.aspose.font.FontType-com.aspose.font.StreamSource-}
```
public static Font open(FontType fontType, StreamSource fontStreamSource)
```


Abre una fuente usando el tipo de fuente y la fuente de flujo.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de fuente. |
| fontStreamSource | [StreamSource](../../com.aspose.font/streamsource) | Fuente de flujo para la fuente. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, String fileName) {#open-com.aspose.font.FontType-java.lang.String-}
```
public static Font open(FontType fontType, String fileName)
```


Abre una fuente usando el tipo de fuente y el nombre del archivo de fuente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo de fuente. |
| fileName | java.lang.String | Nombre de archivo de fuente. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public void save(OutputStream stream)
```


Guarda la fuente en el formato original.

--------------------

> ```
> Note: following Font types are supported for saving:
>  New TTF fonts;
>  TTF Font subsets;
>  CFF Font subsets;
>  Type1 Font subsets.
> ```

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | java.io.OutputStream | Flujo para guardar la fuente. |

### save(String fileName) {#save-java.lang.String-}
```
public void save(String fileName)
```


Guarda la fuente en el formato original.

--------------------

> ```
> Note: following Font types are supported for saving:
>  New TTF fonts;
>  TTF Font subsets;
>  CFF Font subsets;
>  Type1 Font subsets.
> ```

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fileName | java.lang.String | Archivo para guardar la fuente. |

### saveToFormat(OutputStream stream, FontSavingFormats outFormat) {#saveToFormat-java.io.OutputStream-com.aspose.font.FontSavingFormats-}
```
public void saveToFormat(OutputStream stream, FontSavingFormats outFormat)
```


Guarda la fuente en el formato especificado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | java.io.OutputStream | flujo para guardar la fuente |
| outFormat | [FontSavingFormats](../../com.aspose.font/fontsavingformats) | formato deseado |

### setFontFamily(String value) {#setFontFamily-java.lang.String-}
```
public void setFontFamily(String value)
```


Establece la familia de la fuente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String | Nueva familia de fuente. |

### setFontName(String value) {#setFontName-java.lang.String-}
```
public void setFontName(String value)
```


Establece el nombre de la cara de la fuente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String | Nuevo nombre de cara de fuente. |

### setStyle(String value) {#setStyle-java.lang.String-}
```
public void setStyle(String value)
```


Establece el estilo de la fuente. Este es un valor de cadena sin procesar proporcionado por el archivo de fuente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String | Nuevo estilo de fuente. |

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

