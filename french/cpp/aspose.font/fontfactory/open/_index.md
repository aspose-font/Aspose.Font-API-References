---
title: "Aspose::Font::FontFactory::Open méthode"
linktitle: "Open"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::FontFactory::Open méthode. Ouvre une police en utilisant l'objet FontDefinition en C++."
type: docs
weight: 200
url: /fr/cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


Ouvre une police en utilisant l'objet FontDefinition.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | Objet de définition [Font](../../font/). |

### ReturnValue

[Font](../../font/) loaded.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


Ouvre une police, en utilisant le type de police et le tableau d'octets de données de police.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) type. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Tableau d'octets pour charger la police depuis. |

### ReturnValue

[Font](../../font/) loaded.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Ouvre une police en utilisant le type de police et la source du flux.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) type. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Source de flux pour la police. |

### ReturnValue

[Font](../../font/) loaded.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


Ouvre une police en utilisant le type de police et le nom du fichier de police.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) type. |
| fileName | const System::String\& | [Font](../../font/) nom de fichier. |

### ReturnValue

[Font](../../font/) loaded.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
