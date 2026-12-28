---
title: "TtfFont"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die TrueType-Schrift TTF dar."
type: docs
weight: 102
url: /de/java/com.aspose.font/ttffont/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.Font](../../com.aspose.font/font)
```
public class TtfFont extends Font
```

Stellt die TrueType-Schrift (TTF) dar.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [convert(FontType fontType)](#convert-com.aspose.font.FontType-) | Konvertiert die Schrift in ein anderes Format. |
| [convert(FontType fontType, ConversionOptions options)](#convert-com.aspose.font.FontType-com.aspose.font.ConversionOptions-) | Konvertiert die Schrift in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen. |
| [convert(FontType fontType, Collection<Integer> limitingCharacterSet)](#convert-com.aspose.font.FontType-java.util.Collection-java.lang.Integer--) | Konvertiert die Schrift in ein anderes Format mit begrenztem Zeichensatz |
| [convert(FontType fontType, Collection<Integer> limitingCharacterSet, ConversionOptions options)](#convert-com.aspose.font.FontType-java.util.Collection-java.lang.Integer--com.aspose.font.ConversionOptions-) | Konvertiert die Schrift in ein anderes Format mit begrenztem Zeichensatz unter Verwendung der angegebenen Konvertierungsoptionen. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllGlyphIds()](#getAllGlyphIds--) | Gibt ein Array aller Glyph-IDs zurück, die in der Schrift verfügbar sind. |
| [getCffFont()](#getCffFont--) | Liefert die CFF-Schrift, falls vorhanden. |
| [getClass()](#getClass--) |  |
| [getEncoding()](#getEncoding--) | Liefert die Schriftkodierung. |
| [getFontDefinition()](#getFontDefinition--) | Liefert die Schriftdefinition. |
| [getFontFamily()](#getFontFamily--) | Liefert die Schriftfamilie. |
| [getFontName()](#getFontName--) | Liefert den Schriftartnamen. |
| [getFontNames()](#getFontNames--) | Liefert die Schriftnamen. |
| [getFontSaver()](#getFontSaver--) | Liefert die Speicherfunktionalität für die Schrift. |
| [getFontStyle()](#getFontStyle--) | Ruft den Schriftstil ab. |
| [getFontType()](#getFontType--) | Ruft den Schrifttyp ab. |
| [getGlyphAccessor()](#getGlyphAccessor--) | Glyph-Zugriff für Schrift. |
| [getGlyphById(GlyphId id)](#getGlyphById-com.aspose.font.GlyphId-) | Gibt das Glyph anhand der Glyph-ID zurück. |
| [getGlyphById(String glyphName)](#getGlyphById-java.lang.String-) | Gibt das Glyph anhand des Glyph-Namens zurück. |
| [getGlyphById(long id)](#getGlyphById-long-) | Gibt das Glyph anhand der Glyph-ID zurück. |
| [getGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)](#getGlyphComponentsById-com.aspose.font.GlyphId-com.aspose.font.GlyphIdList-) | Liest ein Glyph anhand der übergebenen Glyph-ID und füllt die übergebene Liste von Glyph-IDs mit den Komponenten dieses Glyphs. |
| [getGlyphComponentsById(String glyphName, GlyphIdList componentsToPopulate)](#getGlyphComponentsById-java.lang.String-com.aspose.font.GlyphIdList-) | Liest ein Glyph anhand des übergebenen Glyph-Namens und füllt die übergebene Liste von Glyph-IDs mit den Komponenten dieses Glyphs. |
| [getGlyphComponentsById(long id, GlyphIdList componentsToPopulate)](#getGlyphComponentsById-long-com.aspose.font.GlyphIdList-) | Liest ein Glyph anhand des übergebenen Glyph-Index und füllt die übergebene Liste von Glyph-IDs mit den Komponenten dieses Glyphs. |
| [getGlyphIdType()](#getGlyphIdType--) | Liest die Glyph-ID-Typenspezifikation. |
| [getGlyphsForText(String text)](#getGlyphsForText-java.lang.String-) | Erhalte die Glyph-Darstellung für Text. |
| [getMetrics()](#getMetrics--) | Liest die Schriftmetriken. |
| [getNumGlyphs()](#getNumGlyphs--) | Liest die Anzahl der Glyphs in der Schrift. |
| [getPostscriptNames()](#getPostscriptNames--) | Liest die Postscript-Schriftnamen. |
| [getStyle()](#getStyle--) | Ruft den Schriftstil ab. |
| [getTtfTables()](#getTtfTables--) | Liest die TTF-Tabellen. |
| [hashCode()](#hashCode--) |  |
| [isSymbolic()](#isSymbolic--) | Gibt true zurück, falls die Schrift symbolisch ist. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(FontDefinition fontDefinition)](#open-com.aspose.font.FontDefinition-) | Öffnet eine Schrift, unter Verwendung eines FontDefinition-Objekts. |
| [open(FontType fontType, byte[] fontData)](#open-com.aspose.font.FontType-byte---) | Öffnet eine Schrift, unter Verwendung des Schrifttyps und eines Byte-Arrays mit Schrift-Daten. |
| [open(FontType fontType, StreamSource fontStreamSource)](#open-com.aspose.font.FontType-com.aspose.font.StreamSource-) | Öffnet eine Schrift, unter Verwendung des Schrifttyps und einer Stream-Quelle. |
| [open(FontType fontType, String fileName)](#open-com.aspose.font.FontType-java.lang.String-) | Öffnet eine Schrift, unter Verwendung des Schrifttyps und des Schriftdateinamens. |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Speichert die Schrift im Originalformat. |
| [save(String fileName)](#save-java.lang.String-) | Speichert die Schrift im Originalformat. |
| [saveToFormat(OutputStream stream, FontSavingFormats outFormat)](#saveToFormat-java.io.OutputStream-com.aspose.font.FontSavingFormats-) | Speichert die Schrift im angegebenen Format. |
| [setFontFamily(String value)](#setFontFamily-java.lang.String-) | Setzt die Schriftfamilie. |
| [setFontName(String value)](#setFontName-java.lang.String-) | Setzt den Schriftartnamen. |
| [setStyle(String value)](#setStyle-java.lang.String-) | Setzt den Schriftstil. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### convert(FontType fontType) {#convert-com.aspose.font.FontType-}
```
public Font convert(FontType fontType)
```


Konvertiert die Schrift in ein anderes Format. Hinweis: TTF- und CFF-Schrifttypen werden derzeit nur unterstützt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schriftformattyp, in den konvertiert werden soll. |

**Returns:**
[Font](../../com.aspose.font/font) - Font converted into new format.
### convert(FontType fontType, ConversionOptions options) {#convert-com.aspose.font.FontType-com.aspose.font.ConversionOptions-}
```
public FontConversionResult convert(FontType fontType, ConversionOptions options)
```


Konvertiert die Schrift in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen.

Hinweis: TTF- und CFF-Schriftarten werden jetzt ausschließlich unterstützt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schriftformattyp, in den konvertiert werden soll. |
| options | [ConversionOptions](../../com.aspose.font/conversionoptions) | Optionen, die den Konvertierungsprozess steuern. |

**Returns:**
[FontConversionResult](../../com.aspose.font/fontconversionresult) - A conversion result containing the converted font and additional conversion-specific information, if available.
### convert(FontType fontType, Collection<Integer> limitingCharacterSet) {#convert-com.aspose.font.FontType-java.util.Collection-java.lang.Integer--}
```
public Font convert(FontType fontType, Collection<Integer> limitingCharacterSet)
```


Konvertiert die Schrift in ein anderes Format mit begrenztem Zeichensatz

Hinweis: TTF- und CFF-Schriftarten werden jetzt ausschließlich unterstützt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schriftformattyp, in den konvertiert werden soll. |
| limitingCharacterSet | java.util.Collection<java.lang.Integer> | Eine Sammlung von Zeichen-Codes, die bestimmt, welche Glyphen in die resultierende Schrift eingebunden werden. Übergeben Sie null, um die Schrift zu konvertieren, ohne den Glyphensatz einzuschränken. |

**Returns:**
[Font](../../com.aspose.font/font) - Font converted into new format.
### convert(FontType fontType, Collection<Integer> limitingCharacterSet, ConversionOptions options) {#convert-com.aspose.font.FontType-java.util.Collection-java.lang.Integer--com.aspose.font.ConversionOptions-}
```
public FontConversionResult convert(FontType fontType, Collection<Integer> limitingCharacterSet, ConversionOptions options)
```


Konvertiert die Schrift in ein anderes Format mit begrenztem Zeichensatz unter Verwendung der angegebenen Konvertierungsoptionen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schriftformattyp, in den konvertiert werden soll. |
| limitingCharacterSet | java.util.Collection<java.lang.Integer> | Eine Sammlung von Zeichen-Codes, die bestimmt, welche Glyphen in die resultierende Schrift eingebunden werden. Übergeben Sie null, um die Schrift zu konvertieren, ohne den Glyphensatz einzuschränken. |
| options | [ConversionOptions](../../com.aspose.font/conversionoptions) | Optionen, die den Konvertierungsprozess steuern. |

**Returns:**
[FontConversionResult](../../com.aspose.font/fontconversionresult) - A conversion result containing the converted font and additional conversion-specific information, if available
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAllGlyphIds() {#getAllGlyphIds--}
```
public GlyphId[] getAllGlyphIds()
```


Gibt ein Array aller Glyph‑IDs zurück, die in der Schrift verfügbar sind. Eine Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schriftarttyp abhängt. Eine TTF‑Schrift‑Glyph‑ID kann eine Instanz der Klasse ( GlyphStringId ) oder der Klasse ( GlyphUInt32Id ) sein. Die Glyph‑Adressierung per Name (string) wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Falle einer CFF‑Schrift werden die CFF‑Strukturen verwendet, um Glyphen per Name anzusprechen.

**Returns:**
com.aspose.font.GlyphId[] - Glyph‑Bezeichner.
### getCffFont() {#getCffFont--}
```
public Font getCffFont()
```


Liefert die CFF-Schrift, falls vorhanden.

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


Liefert die Schriftkodierung.

**Returns:**
[IFontEncoding](../../com.aspose.font/ifontencoding) - Font encoding.
### getFontDefinition() {#getFontDefinition--}
```
public FontDefinition getFontDefinition()
```


Liefert die Schriftdefinition.

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - Font definition.
### getFontFamily() {#getFontFamily--}
```
public String getFontFamily()
```


Liefert die Schriftfamilie.

**Returns:**
java.lang.String - Schriftfamilie.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Liefert den Schriftartnamen.

**Returns:**
java.lang.String - Schriftartname.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Liefert die Schriftnamen.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names
### getFontSaver() {#getFontSaver--}
```
public IFontSaver getFontSaver()
```


Liefert die Speicherfunktionalität für die Schrift.

**Returns:**
[IFontSaver](../../com.aspose.font/ifontsaver) - Font save functionality.
### getFontStyle() {#getFontStyle--}
```
public int getFontStyle()
```


Liefert den Schriftstil. Dies ist ein Wert, der berechnet und in einem verallgemeinerten Typ dargestellt wird.

**Returns:**
int - Schriftstil. In der Regel eine Kombination von Konstanten‑Flag‑Werten der Klasse FontStyle oder 0.
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Liefert den Schrifttyp. Gibt den Wert FontType.TTF zurück.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getGlyphAccessor() {#getGlyphAccessor--}
```
public IGlyphAccessor getGlyphAccessor()
```


Schrift‑Glyph‑Zugriff. Ruft Glyphen und Glyph‑Bezeichner ab.

**Returns:**
[IGlyphAccessor](../../com.aspose.font/iglyphaccessor) - Font glyph accessor.
### getGlyphById(GlyphId id) {#getGlyphById-com.aspose.font.GlyphId-}
```
public Glyph getGlyphById(GlyphId id)
```


Gibt die Glyphe anhand ihrer Glyph‑ID zurück. Eine Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schriftarttyp abhängt. Eine TTF‑Schrift‑Glyph‑ID kann eine Instanz der Klasse ( GlyphStringId ) oder der Klasse ( GlyphUInt32Id ) sein. Die Glyph‑Adressierung per Name (string) wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Falle einer CFF‑Schrift werden die CFF‑Strukturen verwendet, um Glyphen per Name anzusprechen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| id | [GlyphId](../../com.aspose.font/glyphid) |  |

**Returns:**
[Glyph](../../com.aspose.font/glyph)
### getGlyphById(String glyphName) {#getGlyphById-java.lang.String-}
```
public Glyph getGlyphById(String glyphName)
```


Gibt die Glyphe anhand ihres Glyph‑Namens zurück. Die Glyph‑Adressierung per Name (string) wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Falle einer CFF‑Schrift werden die CFF‑Strukturen verwendet, um Glyphen per Name anzusprechen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphName | java.lang.String | Glyph‑String‑Bezeichner. |

**Returns:**
[Glyph](../../com.aspose.font/glyph) - Glyph.
### getGlyphById(long id) {#getGlyphById-long-}
```
public Glyph getGlyphById(long id)
```


Gibt das Glyph anhand der Glyph-ID zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| id | long | Glyph‑Index. |

**Returns:**
[Glyph](../../com.aspose.font/glyph) - Glyph.
### getGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate) {#getGlyphComponentsById-com.aspose.font.GlyphId-com.aspose.font.GlyphIdList-}
```
public void getGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```


Liefert eine Glyphe anhand der übergebenen Glyph‑ID und füllt die übergebene Liste von Glyph‑Bezeichnern mit den Komponenten dieser Glyphe. Eine Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schriftarttyp abhängt. Eine TTF‑Schrift‑Glyph‑ID kann eine Instanz der Klasse ( GlyphStringId ) oder der Klasse ( GlyphUInt32Id ) sein. Die Glyph‑Adressierung per Name (string) wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Falle einer CFF‑Schrift werden die CFF‑Strukturen verwendet, um Glyphen per Name anzusprechen.

--------------------

Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die ID‑Liste der Glyph‑Komponenten enthält.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| id | [GlyphId](../../com.aspose.font/glyphid) | Glyph‑ID. |
| componentsToPopulate | [GlyphIdList](../../com.aspose.font/glyphidlist) | Liste von Glyph‑Bezeichnern zum Befüllen. |

### getGlyphComponentsById(String glyphName, GlyphIdList componentsToPopulate) {#getGlyphComponentsById-java.lang.String-com.aspose.font.GlyphIdList-}
```
public void getGlyphComponentsById(String glyphName, GlyphIdList componentsToPopulate)
```


Liest ein Glyph anhand des übergebenen Glyph-Namens und füllt die übergebene Liste von Glyph-IDs mit den Komponenten dieses Glyphs.

--------------------

Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die ID‑Liste der Glyph‑Komponenten enthält.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphName | java.lang.String | Glyph‑Name. |
| componentsToPopulate | [GlyphIdList](../../com.aspose.font/glyphidlist) | Liste von Glyph‑Bezeichnern zum Befüllen. |

### getGlyphComponentsById(long id, GlyphIdList componentsToPopulate) {#getGlyphComponentsById-long-com.aspose.font.GlyphIdList-}
```
public void getGlyphComponentsById(long id, GlyphIdList componentsToPopulate)
```


Liest ein Glyph anhand des übergebenen Glyph-Index und füllt die übergebene Liste von Glyph-IDs mit den Komponenten dieses Glyphs.

--------------------

Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die ID‑Liste der Glyph‑Komponenten enthält.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| id | long | Glyph‑Index. |
| componentsToPopulate | [GlyphIdList](../../com.aspose.font/glyphidlist) | Liste von Glyph‑Bezeichnern zum Befüllen. |

### getGlyphIdType() {#getGlyphIdType--}
```
public GlyphIdType getGlyphIdType()
```


Liest die Glyph-ID-Typenspezifikation.

**Returns:**
[GlyphIdType](../../com.aspose.font/glyphidtype) - Glyph id type specification.
### getGlyphsForText(String text) {#getGlyphsForText-java.lang.String-}
```
public GlyphId[] getGlyphsForText(String text)
```


Erhalte die Glyph-Darstellung für Text.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | java.lang.String | Eingabetext. |

**Returns:**
com.aspose.font.GlyphId[] - GlyphId-Array.
### getMetrics() {#getMetrics--}
```
public IFontMetrics getMetrics()
```


Liest die Schriftmetriken.

**Returns:**
[IFontMetrics](../../com.aspose.font/ifontmetrics) - Font metrics.
### getNumGlyphs() {#getNumGlyphs--}
```
public int getNumGlyphs()
```


Liest die Anzahl der Glyphs in der Schrift.

**Returns:**
int - Anzahl der Glyphen in der Schrift.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Liest die Postscript-Schriftnamen.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Postscript font names.
### getStyle() {#getStyle--}
```
public String getStyle()
```


Ermittelt den Schriftstil. Dies ist ein Rohzeichenkettenwert, der von der Schriftdatei bereitgestellt wird.

**Returns:**
java.lang.String - Schriftstil.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Liest die TTF-Tabellen.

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


Gibt true zurück, falls die Schrift symbolisch ist.

**Returns:**
boolean - Wahr, falls die Schrift symbolisch ist.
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


Öffnet eine Schrift, unter Verwendung eines FontDefinition-Objekts.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontDefinition | [FontDefinition](../../com.aspose.font/fontdefinition) | Schriftdefinitionsobjekt. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, byte[] fontData) {#open-com.aspose.font.FontType-byte---}
```
public static Font open(FontType fontType, byte[] fontData)
```


Öffnet eine Schrift, unter Verwendung des Schrifttyps und eines Byte-Arrays mit Schrift-Daten.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schrifttyp. |
| fontData | byte[] | Byte-Array, um die Schrift zu laden. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, StreamSource fontStreamSource) {#open-com.aspose.font.FontType-com.aspose.font.StreamSource-}
```
public static Font open(FontType fontType, StreamSource fontStreamSource)
```


Öffnet eine Schrift, unter Verwendung des Schrifttyps und einer Stream-Quelle.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schrifttyp. |
| fontStreamSource | [StreamSource](../../com.aspose.font/streamsource) | Stream-Quelle für die Schrift. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, String fileName) {#open-com.aspose.font.FontType-java.lang.String-}
```
public static Font open(FontType fontType, String fileName)
```


Öffnet eine Schrift, unter Verwendung des Schrifttyps und des Schriftdateinamens.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schrifttyp. |
| fileName | java.lang.String | Schriftdateiname. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public void save(OutputStream stream)
```


Speichert die Schrift im Originalformat.

--------------------

> ```
> Note: following Font types are supported for saving:
>  New TTF fonts;
>  TTF Font subsets;
>  CFF Font subsets;
>  Type1 Font subsets.
> ```

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | java.io.OutputStream | Stream zum Speichern der Schrift. |

### save(String fileName) {#save-java.lang.String-}
```
public void save(String fileName)
```


Speichert die Schrift im Originalformat.

--------------------

> ```
> Note: following Font types are supported for saving:
>  New TTF fonts;
>  TTF Font subsets;
>  CFF Font subsets;
>  Type1 Font subsets.
> ```

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fileName | java.lang.String | Datei zum Speichern der Schrift. |

### saveToFormat(OutputStream stream, FontSavingFormats outFormat) {#saveToFormat-java.io.OutputStream-com.aspose.font.FontSavingFormats-}
```
public void saveToFormat(OutputStream stream, FontSavingFormats outFormat)
```


Speichert die Schrift im angegebenen Format.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | java.io.OutputStream | Stream zum Speichern der Schrift |
| outFormat | [FontSavingFormats](../../com.aspose.font/fontsavingformats) | gewünschtes Format |

### setFontFamily(String value) {#setFontFamily-java.lang.String-}
```
public void setFontFamily(String value)
```


Setzt die Schriftfamilie.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String | Neue Schriftfamilie. |

### setFontName(String value) {#setFontName-java.lang.String-}
```
public void setFontName(String value)
```


Setzt den Schriftartnamen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String | Neuer Schriftartname. |

### setStyle(String value) {#setStyle-java.lang.String-}
```
public void setStyle(String value)
```


Setzt den Schriftstil. Dies ist ein Rohzeichenkettenwert, der von der Schriftdatei bereitgestellt wird.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String | Neuer Schriftstil. |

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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

