---
title: "PDFType1EmbeddedFontDefinition"
second_title: "Référence API d'Aspose.Font pour Java"
description: 
type: docs
weight: 77
url: /fr/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## Méthodes

| Méthode | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | Obtient la collection de définitions de fichiers. |
| [getFontName()](#getFontName--) | Renvoie le nom de la police. |
| [getFontNames()](#getFontNames--) | Obtient les noms de police en tant que MultiLanguageString. |
| [getFontType()](#getFontType--) | Obtient le type de la police. |
| [getLength1()](#getLength1--) | Paramètre Length1 provenant des entrées supplémentaires dans un dictionnaire de flux de police intégré. |
| [getLength2()](#getLength2--) | Paramètre Length2 provenant des entrées supplémentaires dans un dictionnaire de flux de police intégré. |
| [getLength3()](#getLength3--) | Paramètre Length3 provenant des entrées supplémentaires dans un dictionnaire de flux de police intégré. |
| [getPostscriptName()](#getPostscriptName--) | Obtient le nom de police PostScript. |
| [getPostscriptNames()](#getPostscriptNames--) | Obtient les noms de police PostScript en tant que MultiLanguageString. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | Renvoie FontDefinition pour la source du flux de police et le type de police. |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | Renvoie FontDefinition pour le fichier de police et le type de police. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | source du flux |
| longueur1 | int | Paramètre Length1 provenant d'entrées supplémentaires dans un dictionnaire de flux de police intégré |
| longueur2 | int | Paramètre Length2 provenant d'entrées supplémentaires dans un dictionnaire de flux de police intégré |
| longueur3 | int | Paramètre Length3 provenant d'entrées supplémentaires dans un dictionnaire de flux de police intégré |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Paramètre | Type | Description |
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


Obtient la collection de définitions de fichiers.

**Returns:**
com.aspose.font.FontFileDefinition[] - Collection de définitions de fichiers.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Renvoie le nom de la police.

**Returns:**
java.lang.String - Nom de la police.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Obtient les noms de police en tant que MultiLanguageString.

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Obtient le type de la police.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


Paramètre Length1 provenant d'entrées supplémentaires dans un dictionnaire de flux de police intégré. La longueur en octets de la partie en texte clair du programme de police Type 1, ou du programme de police TrueType complet, après avoir été décodée à l'aide des filtres spécifiés par l'entrée Filter du flux, le cas échéant.

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


Paramètre Length2 provenant d'entrées supplémentaires dans un dictionnaire de flux de police intégré. La longueur en octets de la partie chiffrée du programme de police Type 1 après avoir été décodée à l'aide des filtres spécifiés par l'entrée Filter du flux.

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


Paramètre Length3 provenant d'entrées supplémentaires dans un dictionnaire de flux de police intégré. La longueur en octets de la partie à contenu fixe du programme de police Type 1 après avoir été décodée à l'aide des filtres spécifiés par l'entrée Filter du flux. Si Length3 vaut 0, cela indique que les 512 zéros et le cleartomark n'ont pas été inclus dans le programme de police FontFile et doivent être ajoutés par le lecteur conforme.

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


Obtient le nom de police PostScript.

**Returns:**
java.lang.String - Nom de police Postscript.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Obtient les noms de police PostScript en tant que MultiLanguageString.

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


Renvoie FontDefinition pour la source du flux de police et le type de police.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | Source du flux de police. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Type de police. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


Renvoie FontDefinition pour le fichier de police et le type de police.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fileName | java.lang.String | Nom du fichier de police. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Type de police. |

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
| Paramètre | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

