---
title: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger méthode"
linktitle: "GetFontCharactersMerger"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger méthode. Obtient une instance de la classe FontCharactersMerger en C++."
type: docs
weight: 200
url: /fr/cpp/aspose.font.factories/textutilsfactory/getfontcharactersmerger/
---
## TextUtilsFactory::GetFontCharactersMerger method


Obtient l'instance de la classe [FontCharactersMerger](../).

```cpp
System::SharedPtr<Common_FontMerger::FontCharactersMerger> Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger(const System::SharedPtr<Font> &primaryFont, const System::SharedPtr<Font> &secondaryFont, FontType outType)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| primaryFont | const System::SharedPtr\<Font\>\& | Police principale à partir de laquelle prendre les glyphes |
| secondaryFont | const System::SharedPtr\<Font\>\& | Police secondaire à partir de laquelle prendre les glyphes |
| outType | FontType | Le format de la police fusionnée en sortie. |

### ReturnValue

Interface de fusion de polices ou null si aucune fusion appropriée n'est trouvée pour le format de police d'entrée

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontCharactersMerger](../../../aspose.font.common_fontmerger/fontcharactersmerger/)
* Class [Font](../../../aspose.font/font/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TextUtilsFactory](../)
* Namespace [Aspose::Font::Factories](../../)
* Library [Aspose.Font for C++](../../../)
