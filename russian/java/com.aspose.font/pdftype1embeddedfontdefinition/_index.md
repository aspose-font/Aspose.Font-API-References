---
title: "PDFType1EmbeddedFontDefinition"
second_title: "Справочник API Aspose.Font для Java"
description: 
type: docs
weight: 77
url: /ru/java/com.aspose.font/pdftype1embeddedfontdefinition/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontDefinition](../../com.aspose.font/fontdefinition)
```
public class PDFType1EmbeddedFontDefinition extends FontDefinition
```
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)](#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileDefinitions()](#getFileDefinitions--) | Получает коллекцию определений файлов. |
| [getFontName()](#getFontName--) | Возвращает имя шрифта. |
| [getFontNames()](#getFontNames--) | Получает имена шрифтов как  MultiLanguageString . |
| [getFontType()](#getFontType--) | Получает тип шрифта. |
| [getLength1()](#getLength1--) | Параметр Length1 из дополнительных записей в словаре встроенного потока шрифта. |
| [getLength2()](#getLength2--) | Параметр Length2 из дополнительных записей в словаре встроенного потока шрифта. |
| [getLength3()](#getLength3--) | Параметр Length3 из дополнительных записей в словаре встроенного потока шрифта. |
| [getPostscriptName()](#getPostscriptName--) | Получает имя PostScript шрифта. |
| [getPostscriptNames()](#getPostscriptNames--) | Получает имена PostScript шрифтов как  MultiLanguageString . |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [open(StreamSource source, FontType fontType)](#open-com.aspose.font.StreamSource-com.aspose.font.FontType-) | Возвращает FontDefinition для источника потока шрифта и типа шрифта. |
| [open(String fileName, FontType fontType)](#open-java.lang.String-com.aspose.font.FontType-) | Возвращает FontDefinition для файла шрифта и типа шрифта. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3) {#PDFType1EmbeddedFontDefinition-com.aspose.font.StreamSource-int-int-int-}
```
public PDFType1EmbeddedFontDefinition(StreamSource source, int length1, int length2, int length3)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | источник потока |
| length1 | int | Параметр Length1 из дополнительных записей в словаре встроенного потока шрифта |
| length2 | int | Параметр Length2 из дополнительных записей в словаре встроенного потока шрифта |
| length3 | int | Параметр Length3 из дополнительных записей в словаре встроенного потока шрифта |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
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


Получает коллекцию определений файлов.

**Returns:**
com.aspose.font.FontFileDefinition[] - Коллекция определений файлов.
### getFontName() {#getFontName--}
```
public String getFontName()
```


Возвращает имя шрифта.

**Returns:**
java.lang.String - Имя шрифта.
### getFontNames() {#getFontNames--}
```
public MultiLanguageString getFontNames()
```


Получает имена шрифтов как  MultiLanguageString .

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Font names as a  MultiLanguageString .
### getFontType() {#getFontType--}
```
public FontType getFontType()
```


Получает тип шрифта.

**Returns:**
[FontType](../../com.aspose.font/fonttype) - Font type.
### getLength1() {#getLength1--}
```
public int getLength1()
```


Параметр Length1 из дополнительных записей в словаре потока встроенного шрифта. Длина в байтах открытой части программы шрифта Type 1 или всей программы шрифта TrueType после декодирования с использованием фильтров, указанных в записи Filter потока, если таковые имеются.

**Returns:**
int
### getLength2() {#getLength2--}
```
public int getLength2()
```


Параметр Length2 из дополнительных записей в словаре потока встроенного шрифта. Длина в байтах зашифрованной части программы шрифта Type 1 после декодирования с использованием фильтров, указанных в записи Filter потока.

**Returns:**
int
### getLength3() {#getLength3--}
```
public int getLength3()
```


Параметр Length3 из дополнительных записей в словаре потока встроенного шрифта. Длина в байтах фиксированной части программы шрифта Type 1 после декодирования с использованием фильтров, указанных в записи Filter потока. Если Length3 равно 0, это указывает, что 512 нулей и команда cleartomark не были включены в программу шрифта FontFile и должны быть добавлены соответствующим считывателем.

**Returns:**
int
### getPostscriptName() {#getPostscriptName--}
```
public String getPostscriptName()
```


Получает имя PostScript шрифта.

**Returns:**
java.lang.String — имя шрифта Postscript.
### getPostscriptNames() {#getPostscriptNames--}
```
public MultiLanguageString getPostscriptNames()
```


Получает имена PostScript шрифтов как  MultiLanguageString .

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


Возвращает FontDefinition для источника потока шрифта и типа шрифта.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| source | [StreamSource](../../com.aspose.font/streamsource) | Источник потока шрифта. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Тип шрифта. |

**Returns:**
[FontDefinition](../../com.aspose.font/fontdefinition) - FontDefinition.
### open(String fileName, FontType fontType) {#open-java.lang.String-com.aspose.font.FontType-}
```
public static FontDefinition open(String fileName, FontType fontType)
```


Возвращает FontDefinition для файла шрифта и типа шрифта.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла шрифта. |
| fontType | [FontType](../../com.aspose.font/fonttype) | Тип шрифта. |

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

