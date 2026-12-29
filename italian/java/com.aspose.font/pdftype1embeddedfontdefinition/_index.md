---
title: "PDFType1EmbeddedFontDefinition"
second_title: "Riferimento API di Aspose.Font per Java"
description: 
type: docs
weight: 77
url: /it/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | Ottiene la collezione di definizioni dei file. |
| [getFontName()](#getFontName--) | Restituisce il nome del font. |
| [getFontNames()](#getFontNames--) | Ottiene i nomi del font come un MultiLanguageString. |
| [getFontType()](#getFontType--) | Ottiene il tipo di Font. |
| [getLength1()](#getLength1--) | Parametro Length1 dalle voci aggiuntive in un dizionario di flusso di font incorporato. |
| [getLength2()](#getLength2--) | Parametro Length2 dalle voci aggiuntive in un dizionario di flusso di font incorporato. |
| [getLength3()](#getLength3--) | Parametro Length3 dalle voci aggiuntive in un dizionario di flusso di font incorporato. |
| [getPostscriptName()](#getPostscriptName--) | Ottiene il nome del font PostScript. |
| [getPostscriptNames()](#getPostscriptNames--) | Ottiene i nomi del font PostScript come un MultiLanguageString. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | Restituisce FontDefinition per la sorgente del flusso del font e il tipo di font. |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | Restituisce FontDefinition per il file del font e il tipo di font. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | sorgente del flusso |
| length1 | int | Parametro Length1 dalle voci aggiuntive in un dizionario di flusso di font incorporato |
| length2 | int | Parametro Length2 dalle voci aggiuntive in un dizionario di flusso di font incorporato |
| length3 | int | Parametro Length3 dalle voci aggiuntive in un dizionario di flusso di font incorporato |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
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


Ottiene la collezione di definizioni dei file.

**Returns:**
com.aspose.font.FontFileDefinition[] - Collezione di definizioni dei file.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Restituisce il nome del font.

**Returns:**
java.lang.String - Nome del font.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Ottiene i nomi del font come un MultiLanguageString.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Ottiene il tipo di Font.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


Parametro Length1 dalle voci aggiuntive in un dizionario di flusso di carattere incorporato. La lunghezza in byte della parte in chiaro del programma di font Type 1, o dell'intero programma di font TrueType, dopo che è stato decodificato usando i filtri specificati dalla voce Filter del flusso, se presenti.

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


Parametro Length2 dalle voci aggiuntive in un dizionario di flusso di carattere incorporato. La lunghezza in byte della parte crittografata del programma di font Type 1 dopo che è stata decodificata usando i filtri specificati dalla voce Filter del flusso.

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


Parametro Length3 dalle voci aggiuntive in un dizionario di flusso di carattere incorporato. La lunghezza in byte della parte a contenuto fisso del programma di font Type 1 dopo che è stata decodificata usando i filtri specificati dalla voce Filter del flusso. Se Length3 è 0, indica che i 512 zeri e cleartomark non sono stati inclusi nel programma di font FontFile e devono essere aggiunti dal lettore conforme.

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


Ottiene il nome del font PostScript.

**Returns:**
java.lang.String - Nome del font Postscript.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Ottiene i nomi del font PostScript come un MultiLanguageString.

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


Restituisce FontDefinition per la sorgente del flusso del font e il tipo di font.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | Origine del flusso di font. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo di Font. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


Restituisce FontDefinition per il file del font e il tipo di font.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fileName | java.lang.String | Nome file del Font. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Tipo di Font. |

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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

