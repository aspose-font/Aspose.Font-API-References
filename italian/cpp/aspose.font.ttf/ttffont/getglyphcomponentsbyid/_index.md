---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById metodo"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById metodo. Ottiene un glifo tramite l'identificatore del glifo fornito e riempie la lista di identificatori di glifo fornita con i componenti di questo glifo. L'id del glifo è un numero univoco per un glifo, dipendente dal tipo di carattere. L'id del glifo del Font TTF può essere un'istanza della classe (GlyphStringId) o della classe (GlyphUInt32Id). È supportato l'indirizzamento dei glifi per nome (stringa) per i Font TTF tramite la mappatura della tabella Post. Nel caso di un Font CFF interno, le strutture CFF sono usate per indirizzare i glifi per nome in C++."
type: docs
weight: 1900
url: /it/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Ottiene un glifo tramite l'identificatore del glifo fornito e riempie la lista di identificatori di glifo fornita con i componenti di questo glifo. L'id del glifo è un numero univoco per un glifo, dipendente dal tipo di carattere. L'id del glifo del TTF [Font](../../../aspose.font/font/) può essere un'istanza della classe ([GlyphStringId](../)) o della classe ([GlyphUInt32Id](../)). È supportato l'indirizzamento dei glifi per nome (stringa) per i Font TTF tramite la mappatura della tabella Post. Nel caso di un [Font](../../../aspose.font/font/) CFF interno, le strutture CFF sono usate per indirizzare i glifi per nome.

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Id del glifo. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Elenco di identificatori di glifo da riempire. |
## Osservazioni


È necessario passare una collezione vuota componentsToPopulate che conterrà l'elenco degli id dei componenti del glifo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Ottiene un glifo per il nome glifo fornito e riempie la lista di identificatori di glifo fornita con i componenti di questo glifo.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| glyphName | const System::String\& | Nome del glifo. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Elenco di identificatori di glifo da riempire. |
## Osservazioni


È necessario passare una collezione vuota componentsToPopulate che conterrà l'elenco degli id dei componenti del glifo.

## Vedi anche

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Ottiene un glifo tramite l'indice del glifo fornito e riempie l'elenco di identificatori di glifo fornito con i componenti di questo glifo.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | const uint32_t\& | Indice del glifo. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Elenco di identificatori di glifo da riempire. |
## Osservazioni


È necessario passare una collezione vuota componentsToPopulate che conterrà l'elenco degli id dei componenti del glifo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
