---
title: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger Methode"
linktitle: "GetFontCharactersMerger"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger Methode. Gibt eine Instanz der Klasse FontCharactersMerger in C++ zurück."
type: docs
weight: 200
url: /de/cpp/aspose.font.factories/textutilsfactory/getfontcharactersmerger/
---
## TextUtilsFactory::GetFontCharactersMerger method


Ruft die Instanz der [FontCharactersMerger](../) Klasse ab.

```cpp
System::SharedPtr<Common_FontMerger::FontCharactersMerger> Aspose::Font::Factories::TextUtilsFactory::GetFontCharactersMerger(const System::SharedPtr<Font> &primaryFont, const System::SharedPtr<Font> &secondaryFont, FontType outType)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| primaryFont | const System::SharedPtr\<Font\>\& | Primäre Schriftart, aus der Glyphen entnommen werden |
| secondaryFont | const System::SharedPtr\<Font\>\& | Sekundäre Schriftart, aus der Glyphen entnommen werden |
| outType | FontType | Das Format der zusammengeführten Ausgabeschriftart. |

### ReturnValue

Schriftarten‑Zusammenführungs‑Schnittstelle oder null, wenn kein geeigneter Zusammenführer für das Eingabe‑Schriftartformat gefunden wurde.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontCharactersMerger](../../../aspose.font.common_fontmerger/fontcharactersmerger/)
* Class [Font](../../../aspose.font/font/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TextUtilsFactory](../)
* Namespace [Aspose::Font::Factories](../../)
* Library [Aspose.Font for C++](../../../)
