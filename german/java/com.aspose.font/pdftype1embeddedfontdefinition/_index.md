---
title: "PDFType1EmbeddedFontDefinition"
second_title: "Aspose.Font für Java API‑Referenz"
description: 
type: docs
weight: 77
url: /de/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | Ruft Dateidefinitionen‑Sammlung ab. |
| [getFontName()](#getFontName--) | Gibt Font‑Name zurück. |
| [getFontNames()](#getFontNames--) | Ruft Font‑Namen als MultiLanguageString ab. |
| [getFontType()](#getFontType--) | Ruft den Schrifttyp ab. |
| [getLength1()](#getLength1--) | Length1‑Parameter aus zusätzlichen Einträgen im eingebetteten Font‑Stream‑Dictionary. |
| [getLength2()](#getLength2--) | Length2‑Parameter aus zusätzlichen Einträgen im eingebetteten Font‑Stream‑Dictionary. |
| [getLength3()](#getLength3--) | Length3‑Parameter aus zusätzlichen Einträgen im eingebetteten Font‑Stream‑Dictionary. |
| [getPostscriptName()](#getPostscriptName--) | Ruft Postscript‑Font‑Name ab. |
| [getPostscriptNames()](#getPostscriptNames--) | Ruft Postscript‑Font‑Namen als MultiLanguageString ab. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | Gibt FontDefinition für Font‑Stream‑Quelle und Font‑Typ zurück. |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | Gibt FontDefinition für Font‑Datei und Font‑Typ zurück. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | Stream‑Quelle |
| length1 | int | Length1‑Parameter aus zusätzlichen Einträgen im eingebetteten Font‑Stream‑Dictionary |
| length2 | int | Length2‑Parameter aus zusätzlichen Einträgen im eingebetteten Font‑Stream‑Dictionary |
| length3 | int | Length3‑Parameter aus zusätzlichen Einträgen im eingebetteten Font‑Stream‑Dictionary |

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


Ruft Dateidefinitionen‑Sammlung ab.

**Returns:**
com.aspose.font.FontFileDefinition[] - Dateidefinitionen‑Sammlung.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Gibt Font‑Name zurück.

**Returns:**
java.lang.String - Font‑Name.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Ruft Font‑Namen als MultiLanguageString ab.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Ruft den Schrifttyp ab.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


Length1-Parameter aus zusätzlichen Einträgen im Wörterbuch eines eingebetteten Schriftstroms. Die Länge in Bytes des Klartextanteils des Type‑1‑Schriftprogramms oder des gesamten TrueType‑Schriftprogramms, nachdem es mit den im Filter‑Eintrag des Stroms angegebenen Filtern, falls vorhanden, dekodiert wurde.

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


Length2-Parameter aus zusätzlichen Einträgen im Wörterbuch eines eingebetteten Schriftstroms. Die Länge in Bytes des verschlüsselten Anteils des Type‑1‑Schriftprogramms, nachdem es mit den im Filter‑Eintrag des Stroms angegebenen Filtern dekodiert wurde.

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


Length3-Parameter aus zusätzlichen Einträgen im Wörterbuch eines eingebetteten Schriftstroms. Die Länge in Bytes des fixen Inhaltsanteils des Type‑1‑Schriftprogramms, nachdem es mit den im Filter‑Eintrag des Stroms angegebenen Filtern dekodiert wurde. Ist Length3 0, bedeutet dies, dass die 512 Nullen und cleartomark nicht im FontFile‑Schriftprogramm enthalten sind und vom konformen Leser hinzugefügt werden müssen.

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


Ruft Postscript‑Font‑Name ab.

**Returns:**
java.lang.String – Postscript‑Schriftname.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Ruft Postscript‑Font‑Namen als MultiLanguageString ab.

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


Gibt FontDefinition für Font‑Stream‑Quelle und Font‑Typ zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | Quelle des Schriftstroms. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schrifttyp. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


Gibt FontDefinition für Font‑Datei und Font‑Typ zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fileName | java.lang.String | Schriftdateiname. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Schrifttyp. |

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

