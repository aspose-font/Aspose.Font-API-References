---
title: "Aspose::Font::Font::Open metodo"
linktitle: "Open"
second_title: "Aspose.Font per C++"
description: "Metodo Aspose::Font::Font::Open. Apre un font, usando il tipo di font e l'array di byte dei dati del font in C++."
type: docs
weight: 2400
url: /it/cpp/aspose.font/font/open/
---
## Font::Open(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) method


Apre un font, usando il tipo di font e l'array di byte dei dati del font.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) tipo. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Array di byte da cui caricare il font. |

### ReturnValue

[Font](../) loaded.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Apre un font, usando il tipo di font e la sorgente stream.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) tipo. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Fonte di flusso per il font. |

### ReturnValue

[Font](../) loaded.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::String\&) method


Apre un font, usando il tipo di font e il nome del file del font.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::String &fileName)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) tipo. |
| fileName | const System::String\& | [Font](../) nome file. |

### ReturnValue

[Font](../) loaded.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) method


Apre un font, usando l'oggetto FontDefinition.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(const System::SharedPtr<Aspose::Font::Sources::FontDefinition> &fontDefinition)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\& | [Font](../) oggetto di definizione. |

### ReturnValue

[Font](../) loaded.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
