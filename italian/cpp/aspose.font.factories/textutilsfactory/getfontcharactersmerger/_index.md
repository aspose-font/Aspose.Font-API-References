---
title: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger metodo"
linktitle: "GetFontCharactersMerger"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger metodo. Ottiene l'istanza della classe FontCharactersMerger in C++."
type: docs
weight: 200
url: /it/cpp/aspose.font.factories/textutilsfactory/getfontcharactersmerger/
---
## TextUtilsFactory::GetFontCharactersMerger method


Ottiene un'istanza della classe [FontCharactersMerger](../).

```cpp
System::SharedPtr<Common_FontMerger::FontCharactersMerger> Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger(const System::SharedPtr<Font> &primaryFont, const System::SharedPtr<Font> &secondaryFont, FontType outType)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| primaryFont | const System::SharedPtr\<Font\>\& | Font primario da cui prendere i glifi |
| secondaryFont | const System::SharedPtr\<Font\>\& | Font secondario da cui prendere i glifi |
| outType | FontType | Il formato del font unito in output. |

### ReturnValue

Interfaccia di fusione dei font o null se non viene trovato alcun fuso appropriato per il formato del font di input

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontCharactersMerger](../../../aspose.font.common_fontmerger/fontcharactersmerger/)
* Class [Font](../../../aspose.font/font/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TextUtilsFactory](../)
* Namespace [Aspose::Font::Factories](../../)
* Library [Aspose.Font for C++](../../../)
