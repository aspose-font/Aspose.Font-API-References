---
title: "Metodo Aspose::Font::FontFactory::Open"
linktitle: "Open"
second_title: "Aspose.Font per C++"
description: "Metodo Aspose::Font::FontFactory::Open. Apre un font, utilizzando l'oggetto FontDefinition in C++."
type: docs
weight: 200
url: /it/cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


Apre un font, usando l'oggetto FontDefinition.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | Oggetto di definizione [Font](../../font/). |

### ReturnValue

[Font](../../font/) loaded.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


Apre un font, usando il tipo di font e l'array di byte dei dati del font.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | FontType | Tipo [Font](../../font/). |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Array di byte da cui caricare il font. |

### ReturnValue

[Font](../../font/) loaded.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Apre un font, usando il tipo di font e la sorgente stream.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | FontType | Tipo [Font](../../font/). |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Fonte di flusso per il font. |

### ReturnValue

[Font](../../font/) loaded.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


Apre un font, usando il tipo di font e il nome del file del font.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | FontType | Tipo [Font](../../font/). |
| fileName | const System::String\& | Nome file [Font](../../font/). |

### ReturnValue

[Font](../../font/) loaded.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
