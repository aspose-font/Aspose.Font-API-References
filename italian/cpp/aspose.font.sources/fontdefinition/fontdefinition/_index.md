---
title: "Aspose::Font::Sources::FontDefinition::FontDefinition costruttore"
linktitle: "FontDefinition"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Sources::FontDefinition::FontDefinition constructor. Crea una definizione di Font multi-file in C++."
type: docs
weight: 100
url: /it/cpp/aspose.font.sources/fontdefinition/fontdefinition/
---
## FontDefinition::FontDefinition(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) multi-file.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(Aspose::Font::FontType fontType, const System::ArrayPtr<System::SharedPtr<FontFileDefinition>> &fileDefinitions)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileDefinitions | const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\& | Array di oggetti [FontFileDefinition](../../fontfiledefinition/). |

## Vedi anche

* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) a file singolo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(Aspose::Font::FontType fontType, const System::SharedPtr<FontFileDefinition> &fileDefinition)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileDefinition | const System::SharedPtr\<FontFileDefinition\>\& | [FontFileDefinition](../../fontfiledefinition/). |

## Vedi anche

* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) a file singolo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(Aspose::Font::FontType fontType, const System::SharedPtr<StreamSource> &streamSource)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| streamSource | const System::SharedPtr\<StreamSource\>\& | Sorgente dello stream del [Font](../../../aspose.font/font/). |

## Vedi anche

* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) a file singolo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(Aspose::Font::FontType fontType, const System::String &fileExtension, const System::SharedPtr<StreamSource> &streamSource)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileExtension | const System::String\& | Estensione file di [Font](../../../aspose.font/font/). |
| streamSource | const System::SharedPtr\<StreamSource\>\& | Sorgente dello stream del [Font](../../../aspose.font/font/). |

## Vedi anche

* Enum [FontType](../../../aspose.font/fonttype/)
* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) multi-file.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::SharedPtr<MultiLanguageString> &fontNames, const System::SharedPtr<MultiLanguageString> &postscriptNames, Aspose::Font::FontType fontType, const System::ArrayPtr<System::SharedPtr<FontFileDefinition>> &fileDefinitions)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontNames | const System::SharedPtr\<MultiLanguageString\>\& | Nomi di [Font](../../../aspose.font/font/). |
| postscriptNames | const System::SharedPtr\<MultiLanguageString\>\& | Nomi Postscript di [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileDefinitions | const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\& | Array di oggetti [FontFileDefinition](../../fontfiledefinition/). |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) multi-file.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::SharedPtr<MultiLanguageString> &fontNames, const System::SharedPtr<MultiLanguageString> &postscriptNames, Aspose::Font::FontType fontType, const System::SharedPtr<FontFileDefinition> &fileDefinition)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontNames | const System::SharedPtr\<MultiLanguageString\>\& | Nomi di [Font](../../../aspose.font/font/). |
| postscriptNames | const System::SharedPtr\<MultiLanguageString\>\& | Nomi Postscript di [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileDefinition | const System::SharedPtr\<FontFileDefinition\>\& | [FontFileDefinition](../../fontfiledefinition/). |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) a file singolo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::String &fontName, Aspose::Font::FontType fontType, const System::SharedPtr<FontFileDefinition> &fileDefinition)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontName | const System::String\& | Nome di [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileDefinition | const System::SharedPtr\<FontFileDefinition\>\& | [FontFileDefinition](../../fontfiledefinition/). |

## Vedi anche

* Class [String](../../../system/string/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) a file singolo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::String &fontName, Aspose::Font::FontType fontType, const System::String &fileExtension, const System::SharedPtr<StreamSource> &streamSource)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontName | const System::String\& | Nome di [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileExtension | const System::String\& | Estensione file di [Font](../../../aspose.font/font/). |
| streamSource | const System::SharedPtr\<StreamSource\>\& | Sorgente dello stream del [Font](../../../aspose.font/font/). |

## Vedi anche

* Class [String](../../../system/string/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) multi-file.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::String &fontName, const System::String &postscriptName, Aspose::Font::FontType fontType, const System::ArrayPtr<System::SharedPtr<FontFileDefinition>> &fileDefinitions)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontName | const System::String\& | Nome di [Font](../../../aspose.font/font/). |
| postscriptName | const System::String\& | Nome Postscript di [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileDefinitions | const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\& | Array di oggetti [FontFileDefinition](../../fontfiledefinition/). |

## Vedi anche

* Class [String](../../../system/string/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontDefinition::FontDefinition(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) constructor


Crea una definizione di [Font](../../../aspose.font/font/) a file singolo.

```cpp
Aspose::Font::Sources::FontDefinition::FontDefinition(const System::String &fontName, const System::String &postscriptName, Aspose::Font::FontType fontType, const System::SharedPtr<FontFileDefinition> &fileDefinition)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontName | const System::String\& | Nome di [Font](../../../aspose.font/font/). |
| postscriptName | const System::String\& | Nome Postscript di [Font](../../../aspose.font/font/). |
| fontType | Aspose::Font::FontType | Tipo del [Font](../../../aspose.font/font/). |
| fileDefinition | const System::SharedPtr\<FontFileDefinition\>\& | [FontFileDefinition](../../fontfiledefinition/). |

## Vedi anche

* Class [String](../../../system/string/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFileDefinition](../../fontfiledefinition/)
* Class [FontDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
