---
title: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger metod"
linktitle: "GetFontCharactersMerger"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger metod. Hämtar en instans av klassen FontCharactersMerger i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.factories/textutilsfactory/getfontcharactersmerger/
---
## TextUtilsFactory::GetFontCharactersMerger method


Hämtar en instans av klassen [FontCharactersMerger](../).

```cpp
System::SharedPtr<Common_FontMerger::FontCharactersMerger> Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger(const System::SharedPtr<Font> &primaryFont, const System::SharedPtr<Font> &secondaryFont, FontType outType)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| primaryFont | const System::SharedPtr\<Font\>\& | Primär font att hämta glyfer från |
| secondaryFont | const System::SharedPtr\<Font\>\& | Sekundär font att hämta glyfer från |
| outType | FontType | Formatet för den sammanslagna utdatafonten. |

### ReturnValue

Gränssnitt för fontsammanfogning eller null om ingen lämplig sammanslagare hittas för indatafontens format

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontCharactersMerger](../../../aspose.font.common_fontmerger/fontcharactersmerger/)
* Class [Font](../../../aspose.font/font/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TextUtilsFactory](../)
* Namespace [Aspose::Font::Factories](../../)
* Library [Aspose.Font for C++](../../../)
