---
title: "Yazı tipi"
second_title: "Aspose.Font Java için API Referansı"
description: "Temel Font sınıfını temsil eder."
type: docs
weight: 33
url: /tr/java/com.aspose.font/font/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.IFont](../../com.aspose.font/ifont), [com.aspose.font.IGlyphAccessor](../../com.aspose.font/iglyphaccessor), [com.aspose.font.IFontSaver](../../com.aspose.font/ifontsaver)
```
public abstract class Font implements IFont, IGlyphAccessor, IFontSaver
```

Temel Font sınıfını temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [convert(FontType fontType)](#convert-com.aspose.font.FontType-) | Yazı tipini başka bir formata dönüştürür. |
| [convert(FontType fontType, ConversionOptions options)](#convert-com.aspose.font.FontType-com.aspose.font.ConversionOptions-) | Yazı tipini belirtilen dönüştürme seçeneklerini kullanarak başka bir formata dönüştürür. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllGlyphIds()](#getAllGlyphIds--) | Yazı tipinde mevcut olan tüm glif kimliklerini döndürür. |
| [getClass()](#getClass--) |  |
| [getEncoding()](#getEncoding--) | Yazı tipi kodlamasını alır. |
| [getFontDefinition()](#getFontDefinition--) | Yazı tipi tanımını alır. |
| [getFontFamily()](#getFontFamily--) | Yazı tipi ailesini alır. |
| [getFontName()](#getFontName--) | Yazı tipi yüz adını alır. |
| [getFontNames()](#getFontNames--) | Yazı tipi adlarını alır. |
| [getFontSaver()](#getFontSaver--) | Yazı tipinin kaydetme işlevselliğini alır. |
| [getFontStyle()](#getFontStyle--) | Yazı tipi stilini alır. |
| [getFontType()](#getFontType--) | Yazı tipi türünü alır. |
| [getGlyphAccessor()](#getGlyphAccessor--) | Yazı tipi glif erişicisi. |
| [getGlyphById(GlyphId id)](#getGlyphById-com.aspose.font.GlyphId-) | Glyph Id'sine göre glyph döndürür. |
| [getGlyphIdType()](#getGlyphIdType--) | Glyph kimliği türü belirtimi. |
| [getGlyphsForText(String text)](#getGlyphsForText-java.lang.String-) | Metin için glif temsillerini alır. |
| [getMetrics()](#getMetrics--) | Yazı tipi ölçümlerini alır. |
| [getNumGlyphs()](#getNumGlyphs--) | Yazı tipindeki glif sayısını alır. |
| [getPostscriptNames()](#getPostscriptNames--) | Postscript yazı tipi adlarını alır. |
| [getStyle()](#getStyle--) | Yazı tipi stilini alır. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(FontDefinition fontDefinition)](#open-com.aspose.font.FontDefinition-) | FontDefinition nesnesini kullanarak bir yazı tipi açar. |
| [open(FontType fontType, byte[] fontData)](#open-com.aspose.font.FontType-byte---) | Yazı tipini, yazı tipi ve yazı veri bayt dizisi kullanarak açar. |
| [open(FontType fontType, StreamSource fontStreamSource)](#open-com.aspose.font.FontType-com.aspose.font.StreamSource-) | Yazı tipini, yazı tipi ve akış kaynağı kullanarak açar. |
| [open(FontType fontType, String fileName)](#open-com.aspose.font.FontType-java.lang.String-) | Yazı tipini, yazı tipi ve yazı dosyası adı kullanarak açar. |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Yazı tipini orijinal biçimde kaydeder. |
| [save(String fileName)](#save-java.lang.String-) | Yazı tipini orijinal biçimde kaydeder. |
| [saveToFormat(OutputStream stream, FontSavingFormats outFormat)](#saveToFormat-java.io.OutputStream-com.aspose.font.FontSavingFormats-) | Yazı tipini belirtilen biçimde kaydeder. |
| [setFontFamily(String value)](#setFontFamily-java.lang.String-) | Yazı tipi ailesini ayarlar. |
| [setFontName(String value)](#setFontName-java.lang.String-) | Yazı tipi yüz adı ayarlar. |
| [setStyle(String value)](#setStyle-java.lang.String-) | Yazı tipi stilini ayarlar. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### convert(FontType fontType) {#convert-com.aspose.font.FontType-}
```
public abstract Font convert(FontType fontType)
```


Yazı tipini başka bir formata dönüştürür.

--------------------

> ```
> Note: TTF Font and CFF font types are supported only.
> ```

fontType Dönüştürülecek yazı tipi formatı.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) |  |

**Returns:**
[Font](../../com.aspose.font/font) - Font converted into new format.
### convert(FontType fontType, ConversionOptions options) {#convert-com.aspose.font.FontType-com.aspose.font.ConversionOptions-}
```
public FontConversionResult convert(FontType fontType, ConversionOptions options)
```


Yazı tipini belirtilen dönüştürme seçeneklerini kullanarak başka bir formata dönüştürür.

Not: TTF ve CFF yazı tipi türleri yalnızca şimdi desteklenmektedir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Dönüştürülecek yazı tipi biçim türü. |
| options | [ConversionOptions](../../com.aspose.font/conversionoptions) | Dönüştürme sürecini kontrol eden seçenekler. |

**Returns:**
[FontConversionResult](../../com.aspose.font/fontconversionresult) - A conversion result containing the converted font and additional conversion-specific information, if available.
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
### getAllGlyphIds() {#getAllGlyphIds--}
```
public abstract GlyphId[] getAllGlyphIds()
```


Yazı tipinde mevcut olan tüm glif kimliklerini döndürür. Glif kimliği, yazı tipi tipine bağlı olarak değişen benzersiz bir sayıdır. örneğin: Type1'in kimliği bir glif adıdır ve ( GlyphStringId ) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ( GlyphInt32Id ) sınıfının bir örneğidir.

**Returns:**
com.aspose.font.GlyphId[] - Glif tanımlayıcıları.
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


Yazı tipi kodlamasını alır.

**Returns:**
[IFontEncoding](../../com.aspose.font/ifontencoding) - Font encoding.
### getFontDefinition() {#getFontDefinition--}
```
public abstract FontDefinition getFontDefinition()
```


Yazı tipi tanımını alır.

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - Font definition.
### getFontFamily() {#getFontFamily--}
```
public abstract String getFontFamily()
```


Yazı tipi ailesini alır.

**Returns:**
java.lang.String - Yazı tipi ailesi.
### getFontName() {#getFontName--}
```
public abstract String getFontName()
```


Yazı tipi yüz adını alır.

**Returns:**
java.lang.String - Yazı tipi yüz adı.
### getFontNames() {#getFontNames--}
```
public abstract MultiLanguageString getFontNames()
```


Yazı tipi adlarını alır.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names.
### getFontSaver() {#getFontSaver--}
```
public IFontSaver getFontSaver()
```


Yazı tipinin kaydetme işlevselliğini alır.

**Returns:**
[IFontSaver](../../com.aspose.font/ifontsaver) - Font save functionality.
### getFontStyle() {#getFontStyle--}
```
public abstract int getFontStyle()
```


Yazı tipi stilini alır. Bu, genelleştirilmiş bir türde hesaplanan ve temsil edilen bir değerdir.

**Returns:**
int - Yazı tipi stili. Genellikle, FontStyle sınıfı sabit bayrak değerlerinin bir kombinasyonu ya da 0.
### getFontType() {#getFontType--}
```
public abstract FontType getFontType()
```


Yazı tipi türünü alır.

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


Yazı tipi glif erişicisi. Glifleri ve glif tanımlayıcılarını alır.

**Returns:**
[IGlyphAccessor](../../com.aspose.font/iglyphaccessor) - Font glyph accessor.
### getGlyphById(GlyphId id) {#getGlyphById-com.aspose.font.GlyphId-}
```
public abstract Glyph getGlyphById(GlyphId id)
```


Glyph kimliğine göre glyph döndürür. Glyph kimliği, font tipine bağlı olarak bir glyph için benzersiz bir sayıdır. GlyphId - türetilmiş nesnedir. örneğin: Type1'in kimliği bir glyph adıdır, ( GlyphStringId ) sınıfının bir örneği. TTF'nin kimliği bir int dizinidir, ( GlyphInt32Id ) sınıfının bir örneği.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| id | [GlyphId](../../com.aspose.font/glyphid) | Glyph kimliği. |

**Returns:**
[Glyph](../../com.aspose.font/glyph) - Glyph.
### getGlyphIdType() {#getGlyphIdType--}
```
public abstract GlyphIdType getGlyphIdType()
```


Glyph kimliği türü belirtimi. 'bytes[]' gerçek tipini bilmesi gereken tüketiciler için.

**Returns:**
[GlyphIdType](../../com.aspose.font/glyphidtype) - Id type specification
### getGlyphsForText(String text) {#getGlyphsForText-java.lang.String-}
```
public GlyphId[] getGlyphsForText(String text)
```


Metin için glif temsillerini alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| text | java.lang.String | Girdi metni. |

**Returns:**
com.aspose.font.GlyphId[] - GlyphId dizisi.
### getMetrics() {#getMetrics--}
```
public abstract IFontMetrics getMetrics()
```


Yazı tipi ölçümlerini alır.

**Returns:**
[IFontMetrics](../../com.aspose.font/ifontmetrics) - Font metrics.
### getNumGlyphs() {#getNumGlyphs--}
```
public abstract int getNumGlyphs()
```


Yazı tipindeki glif sayısını alır.

**Returns:**
int - Font'taki glyph sayısı.
### getPostscriptNames() {#getPostscriptNames--}
```
public abstract MultiLanguageString getPostscriptNames()
```


Postscript yazı tipi adlarını alır.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Postscript font names.
### getStyle() {#getStyle--}
```
public abstract String getStyle()
```


Font stilini alır. Bu, Font dosyası tarafından sağlanan ham bir dize değeridir.

**Returns:**
java.lang.String - Font stili.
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


FontDefinition nesnesini kullanarak bir yazı tipi açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontDefinition | [FontDefinition](../../com.aspose.font/fontdefinition) | Font tanım nesnesi. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, byte[] fontData) {#open-com.aspose.font.FontType-byte---}
```
public static Font open(FontType fontType, byte[] fontData)
```


Yazı tipini, yazı tipi ve yazı veri bayt dizisi kullanarak açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Font türü. |
| fontData | byte[] | Fontu yüklemek için bayt dizisi. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, StreamSource fontStreamSource) {#open-com.aspose.font.FontType-com.aspose.font.StreamSource-}
```
public static Font open(FontType fontType, StreamSource fontStreamSource)
```


Yazı tipini, yazı tipi ve akış kaynağı kullanarak açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Font türü. |
| fontStreamSource | [StreamSource](../../com.aspose.font/streamsource) | Font için akış kaynağı. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### open(FontType fontType, String fileName) {#open-com.aspose.font.FontType-java.lang.String-}
```
public static Font open(FontType fontType, String fileName)
```


Yazı tipini, yazı tipi ve yazı dosyası adı kullanarak açar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | [FontType](../../com.aspose.font/fonttype) | Font türü. |
| fileName | java.lang.String | Font dosya adı. |

**Returns:**
[Font](../../com.aspose.font/font) - Font loaded.
### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public void save(OutputStream stream)
```


Yazı tipini orijinal biçimde kaydeder.

--------------------

> ```
> Note: following Font types are supported for saving:
>  New TTF fonts;
>  TTF Font subsets;
>  CFF Font subsets;
>  Type1 Font subsets.
> ```

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.OutputStream | Fontu kaydetmek için akış. |

### save(String fileName) {#save-java.lang.String-}
```
public void save(String fileName)
```


Yazı tipini orijinal biçimde kaydeder.

--------------------

> ```
> Note: following Font types are supported for saving:
>  New TTF fonts;
>  TTF Font subsets;
>  CFF Font subsets;
>  Type1 Font subsets.
> ```

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileName | java.lang.String | Fontu kaydetmek için dosya. |

### saveToFormat(OutputStream stream, FontSavingFormats outFormat) {#saveToFormat-java.io.OutputStream-com.aspose.font.FontSavingFormats-}
```
public void saveToFormat(OutputStream stream, FontSavingFormats outFormat)
```


Yazı tipini belirtilen biçimde kaydeder.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | java.io.OutputStream | fontu kaydetmek için akış |
| outFormat | [FontSavingFormats](../../com.aspose.font/fontsavingformats) | istenen format |

### setFontFamily(String value) {#setFontFamily-java.lang.String-}
```
public abstract void setFontFamily(String value)
```


Yazı tipi ailesini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String | Yeni Yazı tipi ailesi. |

### setFontName(String value) {#setFontName-java.lang.String-}
```
public abstract void setFontName(String value)
```


Yazı tipi yüz adı ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String | Yeni Yazı tipi yüz adı. |

### setStyle(String value) {#setStyle-java.lang.String-}
```
public abstract void setStyle(String value)
```


Yazı tipi stilini ayarlar. Bu, Yazı tipi dosyası tarafından sağlanan ham bir dize değeridir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String | Yeni Yazı tipi stili. |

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

