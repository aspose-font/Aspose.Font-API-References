---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById Methode"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById-Methode. Ruft ein Glyph anhand der übergebenen Glyph‑Kennung ab und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs. Die Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Die Glyph‑ID einer TTF‑Schrift kann eine Instanz der Klasse (GlyphStringId) oder der Klasse (GlyphUInt32Id) sein. Die Adressierung von Glyphen per Name (String) wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Fall einer CFF‑Schrift werden die CFF‑Strukturen verwendet, um Glyphen per Name in C++ anzusprechen."
type: docs
weight: 1900
url: /de/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Ruft ein Glyph anhand der übergebenen Glyph‑Kennung ab und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs. Die Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Die Glyph‑ID einer TTF [Font](../../../aspose.font/font/) kann eine Instanz der Klasse ([GlyphStringId](../)) oder der Klasse ([GlyphUInt32Id](../)) sein. Die Adressierung von Glyphen per Name (String) wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Fall einer CFF [Font](../../../aspose.font/font/) werden die CFF‑Strukturen verwendet, um Glyphen per Name anzusprechen.

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| ID | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph‑ID. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Liste der zu füllenden Glyph‑Kennungen. |
## Hinweise


Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die Liste der Glyph‑Komponenten‑IDs enthält.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Liest ein Glyph anhand des übergebenen Glyph‑Namens und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphName | const System::String\& | Glyph‑Name. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Liste der zu füllenden Glyph‑Kennungen. |
## Hinweise


Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die Liste der Glyph‑Komponenten‑IDs enthält.

## Siehe auch

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Liest ein Glyph anhand des übergebenen Glyph‑Index und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| ID | const uint32_t\& | Glyph‑Index. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Liste der zu füllenden Glyph‑Kennungen. |
## Hinweise


Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die Liste der Glyph‑Komponenten‑IDs enthält.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
