---
title: "PDFType1EmbeddedFontDefinition"
second_title: "Aspose.Font Java için API Referansı"
description: 
type: docs
weight: 77
url: /tr/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | Dosya tanımları koleksiyonunu alır. |
| [getFontName()](#getFontName--) | Yazı tipi adını döndürür. |
| [getFontNames()](#getFontNames--) | Yazı tipi adlarını MultiLanguageString olarak alır. |
| [getFontType()](#getFontType--) | Yazı tipi türünü alır. |
| [getLength1()](#getLength1--) | Gömülü yazı tipi akış sözlüğündeki ek girişlerden Length1 parametresi. |
| [getLength2()](#getLength2--) | Gömülü yazı tipi akış sözlüğündeki ek girişlerden Length2 parametresi. |
| [getLength3()](#getLength3--) | Gömülü yazı tipi akış sözlüğündeki ek girişlerden Length3 parametresi. |
| [getPostscriptName()](#getPostscriptName--) | Postscript yazı tipi adını alır. |
| [getPostscriptNames()](#getPostscriptNames--) | Postscript yazı tipi adlarını MultiLanguageString olarak alır. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | Yazı tipi akış kaynağı ve yazı tipi türü için FontDefinition döndürür. |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | Yazı tipi dosyası ve yazı tipi türü için FontDefinition döndürür. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | akış kaynağı |
| length1 | int | Gömülü bir font akışı sözlüğündeki ek girişlerden Length1 parametresi |
| length2 | int | Gömülü bir font akışı sözlüğündeki ek girişlerden Length2 parametresi |
| length3 | int | Gömülü bir font akışı sözlüğündeki ek girişlerden Length3 parametresi |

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


Dosya tanımları koleksiyonunu alır.

**Returns:**
com.aspose.font.FontFileDefinition[] - Dosya tanımları koleksiyonu.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Yazı tipi adını döndürür.

**Returns:**
java.lang.String - Font adı.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Yazı tipi adlarını MultiLanguageString olarak alır.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Yazı tipi türünü alır.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


Gömülü bir font akışı sözlüğündeki ek girişlerden Length1 parametresi. Akışın Filter girişinde belirtilen filtreler kullanılarak (varsa) çözüldükten sonra Type 1 font programının temiz metin kısmının veya tüm TrueType font programının bayt cinsinden uzunluğu.

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


Gömülü bir font akışı sözlüğündeki ek girişlerden Length2 parametresi. Akışın Filter girişinde belirtilen filtreler kullanılarak çözüldükten sonra Type 1 font programının şifreli kısmının bayt cinsinden uzunluğu.

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


Gömülü bir font akışı sözlüğündeki ek girişlerden Length3 parametresi. Akışın Filter girişinde belirtilen filtreler kullanılarak çözüldükten sonra Type 1 font programının sabit içerikli kısmının bayt cinsinden uzunluğu. Length3 0 ise, 512 sıfır ve cleartomark'ın FontFile font programına dahil edilmediğini gösterir ve uyumlu okuyucu tarafından eklenmelidir.

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


Postscript yazı tipi adını alır.

**Returns:**
java.lang.String - Postscript Font adı.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Postscript yazı tipi adlarını MultiLanguageString olarak alır.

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


Yazı tipi akış kaynağı ve yazı tipi türü için FontDefinition döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | Font akışı kaynağı. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Font türü. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


Yazı tipi dosyası ve yazı tipi türü için FontDefinition döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fileName | java.lang.String | Font dosya adı. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Font türü. |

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

