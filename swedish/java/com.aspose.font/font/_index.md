---
title: "Font"
second_title: "Aspose.Font för Java API-referens"
description: "Representerar basklassen Font."
type: docs
weight: 33
url: /sv/java/com.aspose.font/font/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.IFont](../../com.aspose.font/ifont), [com.aspose.font.IGlyphAccessor](../../com.aspose.font/iglyphaccessor), [com.aspose.font.IFontSaver](../../com.aspose.font/ifontsaver)
```
public abstract class Font implements IFont, IGlyphAccessor, IFontSaver
```

Representerar basklassen Font.
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [convert(FontType fontType)](#convert-com.aspose.font.FontType-) | Konverterar Font till ett annat format. |
| [convert(FontType fontType, ConversionOptions options)](#convert-com.aspose.font.FontType-com.aspose.font.ConversionOptions-) | Konverterar fonten till ett annat format med de angivna konverteringsalternativen. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllGlyphIds()](#getAllGlyphIds--) | Returnerar alla glyf‑id:n som finns i teckensnittet. |
| [getClass()](#getClass--) |  |
| [getEncoding()](#getEncoding--) | Hämtar Font‑kodning. |
| [getFontDefinition()](#getFontDefinition--) | Hämtar Font‑definition. |
| [getFontFamily()](#getFontFamily--) | Hämtar Font‑familj. |
| [getFontName()](#getFontName--) | Hämtar Font‑ansiktsnamn. |
| [getFontNames()](#getFontNames--) | Hämtar Font‑namn. |
| [getFontSaver()](#getFontSaver--) | Hämtar Font‑sparfunktion. |
| [getFontStyle()](#getFontStyle--) | Hämtar teckensnittsstil. |
| [getFontType()](#getFontType--) | Hämtar teckensnittstyp. |
| [getGlyphAccessor()](#getGlyphAccessor--) | Teckensnittsglyfåtkomst. |
| [getGlyphById(GlyphId id)](#getGlyphById-com.aspose.font.GlyphId-) | Returnerar glyph efter glyph‑Id. |
| [getGlyphIdType()](#getGlyphIdType--) | Specifikation av glyph‑id‑typ. |
| [getGlyphsForText(String text)](#getGlyphsForText-java.lang.String-) | Hämtar glyfrepresentation för text. |
| [getMetrics()](#getMetrics--) | Hämtar teckensnittsmått. |
| [getNumGlyphs()](#getNumGlyphs--) | Hämtar antalet glyfer i teckensnittet. |
| [getPostscriptNames()](#getPostscriptNames--) | Hämtar PostScript-teckensnittsnamn. |
| [getStyle()](#getStyle--) | Hämtar teckensnittsstil. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(FontDefinition fontDefinition)](#open-com.aspose.font.FontDefinition-) | Öppnar ett teckensnitt med FontDefinition-objekt. |
| [open(FontType fontType, byte[] fontData)](#open-com.aspose.font.FontType-byte---) | Öppnar ett teckensnitt med teckensnittstyp och teckensnittsdata som bytearray. |
| [open(FontType fontType, StreamSource fontStreamSource)](#open-com.aspose.font.FontType-com.aspose.font.StreamSource-) | Öppnar ett teckensnitt med teckensnittstyp och strömkälla. |
| [open(FontType fontType, String fileName)](#open-com.aspose.font.FontType-java.lang.String-) | Öppnar ett teckensnitt med teckensnittstyp och teckensnittfilnamn. |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Sparar teckensnittet i originalformat. |
| [save(String fileName)](#save-java.lang.String-) | Sparar teckensnittet i originalformat. |
| [saveToFormat(OutputStream stream, FontSavingFormats outFormat)](#saveToFormat-java.io.OutputStream-com.aspose.font.FontSavingFormats-) | Sparar teckensnittet i angivet format. |
| [setFontFamily(String value)](#setFontFamily-java.lang.String-) | Ställer in teckensnittsfamilj. |
| [setFontName(String value)](#setFontName-java.lang.String-) | Ställer in teckensnittets ansiktsnamn. |
| [setStyle(String value)](#setStyle-java.lang.String-) | Ställer in teckensnittsstil. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### convert(FontType fontType) {#convert-com.aspose.font.FontType-}
```
public abstract Font convert(FontType fontType)
```


Konverterar Font till ett annat format.

--------------------

> ```
> Note: TTF Font and CFF font types are supported only.
> ```

fontType Teckensnittets formattyp att konvertera till.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) |  |

**Returns:**
[Font](../../com.aspose.font/font) - Font converted into new format.
### convert(FontType fontType, ConversionOptions options) {#convert-com.aspose.font.FontType-com.aspose.font.ConversionOptions-}
```
public FontConversionResult convert(FontType fontType, ConversionOptions options)
```


Konverterar fonten till ett annat format med de angivna konverteringsalternativen.

Obs: TTF- och CFF-typsnittstyper stöds nu endast.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Typsnittformat att konvertera till. |
| options | [ConversionOptions](../../com.aspose.font/conversionoptions) | Alternativ som styr konverteringsprocessen. |

**Returns:**
[FontConversionResult](../../com.aspose.font/fontconversionresult) - A conversion result containing the converted font and additional conversion-specific information, if available.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAllGlyphIds() {#getAllGlyphIds--}
```
public abstract GlyphId[] getAllGlyphIds()
```


Returnerar alla glyf‑id:n som finns i teckensnittet. Glyf‑id är ett unikt nummer för en glyf, som beror på teckensnittstypen. Till exempel: Type1:s id är ett glyfnamn, en instans av klassen ( GlyphStringId ). TTF:s id är ett heltalsindex, en instans av klassen ( GlyphInt32Id ).

**Returns:**
com.aspose.font.GlyphId[] - Glyfid-identifierare.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getEncoding() {#getEncoding--}
```
public abstract IFontEncoding getEncoding()
```


Hämtar Font‑kodning.

**Returns:**
[IFontEncoding](../../com.aspose.font/ifontencoding) - Font encoding.
### getFontDefinition() {#getFontDefinition--}
```
public abstract FontDefinition getFontDefinition()
```


Hämtar Font‑definition.

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - Font definition.
### getFontFamily() {#getFontFamily--}
```
public abstract String getFontFamily()
```


Hämtar Font‑familj.

**Returns:**
java.lang.String - Typsnittsfamilj.
### getFontName() {#getFontName--}
```
public abstract String getFontName()
```


Hämtar Font‑ansiktsnamn.

**Returns:**
java.lang.String - Typsnittets ansiktsnamn.
### getFontNames() {#getFontNames--}
```
public abstract MultiLanguageString getFontNames()
```


Hämtar Font‑namn.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names.
### getFontSaver() {#getFontSaver--}
```
public IFontSaver getFontSaver()
```


Hämtar Font‑sparfunktion.

**Returns:**
[IFontSaver](../../com.aspose.font/ifontsaver) - Font save functionality.
### getFontStyle() {#getFontStyle--}
```
public abstract int getFontStyle()
```


Hämtar typsnittsstil. Detta är ett värde som beräknas och representeras i en generaliserad typ.

**Returns:**
int - Typsnittsstil. Vanligtvis en kombination av konstantflaggvärden i FontStyle-klassen eller 0.
### getFontType() {#getFontType--}
```
public abstract FontType getFontType()
```


Hämtar teckensnittstyp.

--------------------

> ```
> Type1, TrueType etc.
> ```

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getGlyphAccessor() {#getGlyphAccessor--}
```
public IGlyphAccessor getGlyphAccessor()
```


Typsnittsglyfåtkomst. Hämtar glyfer och glyfidenterifierare.

**Returns:**
[IGlyphAccessor](../../com.aspose.font/iglyphaccessor) - Font glyph accessor.
### getGlyphById(GlyphId id) {#getGlyphById-com.aspose.font.GlyphId-}
```
public abstract Glyph getGlyphById(GlyphId id)
```


Returnerar tecken efter tecken‑Id. Glyph‑id är ett unikt nummer för ett tecken, som är beroende av teckensnittstyp. GlyphId – härlett objekt. Till exempel: Type1:s id är ett teckennamn, en instans av ( GlyphStringId ) klass. TTF:s id är ett heltalsindex, en instans av ( GlyphInt32Id ) klass.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | [GlyphId](../../com.aspose.font/glyphid) | Glyfid. |

**Returns:**
[Glyph](../../com.aspose.font/glyph) - Glyph.
### getGlyphIdType() {#getGlyphIdType--}
```
public abstract GlyphIdType getGlyphIdType()
```


Specifikation av glyph‑id‑typ. För konsumenter som behöver känna till den faktiska typen av 'bytes[]'.

**Returns:**
[GlyphIdType](../../com.aspose.font/glyphidtype) - Id type specification
### getGlyphsForText(String text) {#getGlyphsForText-java.lang.String-}
```
public GlyphId[] getGlyphsForText(String text)
```


Hämtar glyfrepresentation för text.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | java.lang.String | Inmatningstext. |

**Returns:**
com.aspose.font.GlyphId[] - GlyphId-array.
### getMetrics() {#getMetrics--}
```
public abstract IFontMetrics getMetrics()
```


Hämtar teckensnittsmått.

**Returns:**
[IFontMetrics](../../com.aspose.font/ifontmetrics) - Font metrics.
### getNumGlyphs() {#getNumGlyphs--}
```
public abstract int getNumGlyphs()
```


Hämtar antalet glyfer i teckensnittet.

**Returns:**
int - Antal glyfer i teckensnittet.
### getPostscriptNames() {#getPostscriptNames--}
```
public abstract MultiLanguageString getPostscriptNames()
```


Hämtar PostScript-teckensnittsnamn.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Postscript font names.
### getStyle() {#getStyle--}
```
public abstract String getStyle()
```


Hämtar teckensnittsstil. Detta är ett rått strängvärde som tillhandahålls av teckensnittsfilen.

**Returns:**
java.lang.String - Teckensnittsstil.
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




### open(FontDefinition fontDefinition) {#open-com.aspose.font.FontDefinition-}
```
public static Font open(FontDefinition fontDefinition)
```


Öppnar ett teckensnitt med FontDefinition-objekt.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontDefinition | [FontDefinition](../../com.aspose.font/fontdefinition) | Teckensnittsdefinitionsobjekt. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, byte[] fontData) {#open-com.aspose.font.FontType-byte---}
```
public static Font open(FontType fontType, byte[] fontData)
```


Öppnar ett teckensnitt med teckensnittstyp och teckensnittsdata som bytearray.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Teckensnittstyp. |
| fontData | byte[] | Byte-array för att läsa in teckensnitt från. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, StreamSource fontStreamSource) {#open-com.aspose.font.FontType-com.aspose.font.StreamSource-}
```
public static Font open(FontType fontType, StreamSource fontStreamSource)
```


Öppnar ett teckensnitt med teckensnittstyp och strömkälla.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Teckensnittstyp. |
| fontStreamSource | [StreamSource](../../com.aspose.font/streamsource) | Strömkälla för teckensnitt. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, String fileName) {#open-com.aspose.font.FontType-java.lang.String-}
```
public static Font open(FontType fontType, String fileName)
```


Öppnar ett teckensnitt med teckensnittstyp och teckensnittfilnamn.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Teckensnittstyp. |
| fileName | java.lang.String | Teckensnittfilnamn. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public void save(OutputStream stream)
```


Sparar teckensnittet i originalformat.

--------------------

> ```
> Note: following Font types are supported for saving:
>  New TTF fonts;
>  TTF Font subsets;
>  CFF Font subsets;
>  Type1 Font subsets.
> ```

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | java.io.OutputStream | Ström för att spara teckensnitt. |

### save(String fileName) {#save-java.lang.String-}
```
public void save(String fileName)
```


Sparar teckensnittet i originalformat.

--------------------

> ```
> Note: following Font types are supported for saving:
>  New TTF fonts;
>  TTF Font subsets;
>  CFF Font subsets;
>  Type1 Font subsets.
> ```

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fileName | java.lang.String | Fil för att spara teckensnitt. |

### saveToFormat(OutputStream stream, FontSavingFormats outFormat) {#saveToFormat-java.io.OutputStream-com.aspose.font.FontSavingFormats-}
```
public void saveToFormat(OutputStream stream, FontSavingFormats outFormat)
```


Sparar teckensnittet i angivet format.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | java.io.OutputStream | ström för att spara teckensnitt |
| outFormat | [FontSavingFormats](../../com.aspose.font/fontsavingformats) | önskat format |

### setFontFamily(String value) {#setFontFamily-java.lang.String-}
```
public abstract void setFontFamily(String value)
```


Ställer in teckensnittsfamilj.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String | Ny teckensnittsfamilj. |

### setFontName(String value) {#setFontName-java.lang.String-}
```
public abstract void setFontName(String value)
```


Ställer in teckensnittets ansiktsnamn.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String | Nytt teckensnittsansiktsnamn. |

### setStyle(String value) {#setStyle-java.lang.String-}
```
public abstract void setStyle(String value)
```


Ställer in teckensnittsstil. Detta är ett rått strängvärde som tillhandahålls av teckensnittsfilen.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String | Ny typsnittsstil. |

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

