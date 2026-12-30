---
title: "PDFType1EmbeddedFontDefinition"
second_title: "Aspose.Font för Java API-referens"
description: 
type: docs
weight: 77
url: /sv/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | Hämtar samling av fildefinitioner. |
| [getFontName()](#getFontName--) | Returnerar typsnittsnamn. |
| [getFontNames()](#getFontNames--) | Hämtar typsnittsnamn som en  MultiLanguageString . |
| [getFontType()](#getFontType--) | Hämtar teckensnittstyp. |
| [getLength1()](#getLength1--) | Length1-parameter från ytterligare poster i en inbäddad typsnittströmsordbok. |
| [getLength2()](#getLength2--) | Length2-parameter från ytterligare poster i en inbäddad typsnittströmsordbok. |
| [getLength3()](#getLength3--) | Length3-parameter från ytterligare poster i en inbäddad typsnittströmsordbok. |
| [getPostscriptName()](#getPostscriptName--) | Hämtar postscript-typsnittsnamn. |
| [getPostscriptNames()](#getPostscriptNames--) | Hämtar postscript-typsnittsnamn som en  MultiLanguageString . |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | Returnerar FontDefinition för typsnittströmkälla och typsnittstyp. |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | Returnerar FontDefinition för typsnittfil och typsnittstyp. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | strömkälla |
| length1 | int | Length1-parameter från ytterligare poster i en inbäddad typsnittströmsordbok |
| length2 | int | Length2-parameter från ytterligare poster i en inbäddad typsnittströmsordbok |
| length3 | int | Length3-parameter från ytterligare poster i en inbäddad typsnittströmsordbok |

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


Hämtar samling av fildefinitioner.

**Returns:**
com.aspose.font.FontFileDefinition[] - Samling av fildefinitioner.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Returnerar typsnittsnamn.

**Returns:**
java.lang.String - Typsnittsnamn.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Hämtar typsnittsnamn som en  MultiLanguageString .

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Hämtar teckensnittstyp.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


Length1‑parameter från ytterligare poster i en inbäddad teckensnittströmsordbok. Längden i byte för den klartextdel av Type 1‑teckensnittprogrammet, eller hela TrueType‑teckensnittprogrammet, efter att den har avkodats med de filter som anges i strömmens Filter‑post, om någon.

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


Length2‑parameter från ytterligare poster i en inbäddad teckensnittströmsordbok. Längden i byte för den krypterade delen av Type 1‑teckensnittprogrammet efter att den har avkodats med de filter som anges i strömmens Filter‑post.

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


Length3‑parameter från ytterligare poster i en inbäddad teckensnittströmsordbok. Längden i byte för den fasta innehållsdelen av Type 1‑teckensnittprogrammet efter att den har avkodats med de filter som anges i strömmens Filter‑post. Om Length3 är 0 indikerar det att de 512 nollorna och cleartomark inte har inkluderats i FontFile‑teckensnittprogrammet och ska läggas till av en kompatibel läsare.

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


Hämtar postscript-typsnittsnamn.

**Returns:**
java.lang.String – Postscript‑teckensnittnamn.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Hämtar postscript-typsnittsnamn som en  MultiLanguageString .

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


Returnerar FontDefinition för typsnittströmkälla och typsnittstyp.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | Källa för teckensnittström. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Teckensnittstyp. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


Returnerar FontDefinition för typsnittfil och typsnittstyp.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fileName | java.lang.String | Teckensnittfilnamn. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Teckensnittstyp. |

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

