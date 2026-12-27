---
title: "Aspose::Font::Sources::FontDefinition::FontDefinition constructor"
linktitle: "FontDefinition"
second_title: "Aspose.Font para C++"
description: "Constructor Aspose::Font::Sources::FontDefinition::FontDefinition. Crea una definición de fuente de varios archivos en C++."
type: docs
weight: 100
url: /es/cpp/aspose.font.sources/fontdefinition/fontdefinition/
---
## FontDefinition::FontDefinition(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de varios archivos.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(Aspose::Font::FontType fontType, const System::ArrayPtr<System::SharedPtr<FontFileDefinition>> &fileDefinitions)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileDefinitions | const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\& | Matriz de objetos [FontFileDefinition](../../fontfiledefinition/). |

## Ver también

* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de un solo archivo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(Aspose::Font::FontType fontType, const System::SharedPtr<FontFileDefinition> &fileDefinition)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileDefinition | const System::SharedPtr\<FontFileDefinition\>\& | [FontFileDefinition](../../fontfiledefinition/). |

## Ver también

* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de un solo archivo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(Aspose::Font::FontType fontType, const System::SharedPtr<StreamSource> &streamSource)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| streamSource | const System::SharedPtr\<StreamSource\>\& | Origen del flujo de [Font](../../../aspose.font/font/). |

## Ver también

* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de un solo archivo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(Aspose::Font::FontType fontType, const System::String &fileExtension, const System::SharedPtr<StreamSource> &streamSource)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileExtension | const System::String\& | Extensión de archivo [Font](../../../aspose.font/font/). |
| streamSource | const System::SharedPtr\<StreamSource\>\& | Origen del flujo de [Font](../../../aspose.font/font/). |

## Ver también

* Enum [FontType](../../../aspose.font/fonttype/)
* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de varios archivos.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::SharedPtr<MultiLanguageString> &fontNames, const System::SharedPtr<MultiLanguageString> &postscriptNames, Aspose::Font::FontType fontType, const System::ArrayPtr<System::SharedPtr<FontFileDefinition>> &fileDefinitions)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontNames | const System::SharedPtr\<MultiLanguageString\>\& | Nombres de [Font](../../../aspose.font/font/). |
| postscriptNames | const System::SharedPtr\<MultiLanguageString\>\& | Nombres Postscript de [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileDefinitions | const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\& | Matriz de objetos [FontFileDefinition](../../fontfiledefinition/). |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de varios archivos.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::SharedPtr<MultiLanguageString> &fontNames, const System::SharedPtr<MultiLanguageString> &postscriptNames, Aspose::Font::FontType fontType, const System::SharedPtr<FontFileDefinition> &fileDefinition)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontNames | const System::SharedPtr\<MultiLanguageString\>\& | Nombres de [Font](../../../aspose.font/font/). |
| postscriptNames | const System::SharedPtr\<MultiLanguageString\>\& | Nombres Postscript de [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileDefinition | const System::SharedPtr\<FontFileDefinition\>\& | [FontFileDefinition](../../fontfiledefinition/). |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de un solo archivo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::String &fontName, Aspose::Font::FontType fontType, const System::SharedPtr<FontFileDefinition> &fileDefinition)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontName | const System::String\& | Nombre de [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileDefinition | const System::SharedPtr\<FontFileDefinition\>\& | [FontFileDefinition](../../fontfiledefinition/). |

## Ver también

* Class [String](../../../system/string/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de un solo archivo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::String &fontName, Aspose::Font::FontType fontType, const System::String &fileExtension, const System::SharedPtr<StreamSource> &streamSource)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontName | const System::String\& | Nombre de [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileExtension | const System::String\& | Extensión de archivo [Font](../../../aspose.font/font/). |
| streamSource | const System::SharedPtr\<StreamSource\>\& | Origen del flujo de [Font](../../../aspose.font/font/). |

## Ver también

* Class [String](../../../system/string/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de varios archivos.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::String &fontName, const System::String &postscriptName, Aspose::Font::FontType fontType, const System::ArrayPtr<System::SharedPtr<FontFileDefinition>> &fileDefinitions)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontName | const System::String\& | Nombre de [Font](../../../aspose.font/font/). |
| postscriptName | const System::String\& | Nombre Postscript de [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileDefinitions | const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\& | Matriz de objetos [FontFileDefinition](../../fontfiledefinition/). |

## Ver también

* Class [String](../../../system/string/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) constructor


Crea una definición de [Font](../../../aspose.font/font/) de un solo archivo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::String &fontName, const System::String &postscriptName, Aspose::Font::FontType fontType, const System::SharedPtr<FontFileDefinition> &fileDefinition)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontName | const System::String\& | Nombre de [Font](../../../aspose.font/font/). |
| postscriptName | const System::String\& | Nombre Postscript de [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo de [Font](../../../aspose.font/font/). |
| fileDefinition | const System::SharedPtr\<FontFileDefinition\>\& | [FontFileDefinition](../../fontfiledefinition/). |

## Ver también

* Class [String](../../../system/string/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
