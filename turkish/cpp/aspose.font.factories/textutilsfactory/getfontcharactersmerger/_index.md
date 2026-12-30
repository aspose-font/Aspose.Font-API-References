---
title: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger method"
linktitle: "GetFontCharactersMerger"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger method. C++'da FontCharactersMerger sınıfının örneğini alır."
type: docs
weight: 200
url: /tr/cpp/aspose.font.factories/textutilsfactory/getfontcharactersmerger/
---
## TextUtilsFactory::GetFontCharactersMerger method


[FontCharactersMerger](../) sınıfının örneğini alır.

```cpp
System::SharedPtr<Common_FontMerger::FontCharactersMerger> Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger(const System::SharedPtr<Font> &primaryFont, const System::SharedPtr<Font> &secondaryFont, FontType outType)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| primaryFont | const System::SharedPtr\<Font\>\& | Gliflerin alınacağı birincil font |
| secondaryFont | const System::SharedPtr\<Font\>\& | Glifleri alacak Secondary font |
| outType | FontType | Çıktı birleştirilmiş yazı tipinin biçimi. |

### ReturnValue

Yazı tipleri birleştirici arayüzü veya giriş yazı tipi biçimi için uygun birleştirici bulunamazsa null

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontCharactersMerger](../../../aspose.font.common_fontmerger/fontcharactersmerger/)
* Class [Font](../../../aspose.font/font/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TextUtilsFactory](../)
* Namespace [Aspose::Font::Factories](../../)
* Library [Aspose.Font for C++](../../../)
