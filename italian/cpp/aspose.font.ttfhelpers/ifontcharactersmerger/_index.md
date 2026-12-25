---
title: "classe Aspose::Font::TtfHelpers::IFontCharactersMerger"
linktitle: "IFontCharactersMerger"
second_title: "Aspose.Font per C++"
description: "classe Aspose::Font::TtfHelpers::IFontCharactersMerger. Dichiarazione della funzionalità di supporto per unire i font TrueType. Il font passato come parametro font1 è considerato primario. Ciò significa che molte caratteristiche, relative al font finale unito, come metriche, struttura di codifica e altre, saranno prese da questo font primario in C++."
type: docs
weight: 200
url: /it/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger class


Dichiarazione della funzionalità di supporto per unire i font TrueType. [Font](../../aspose.font/font/) che viene passato come parametro font1 è considerato primario. Ciò significa che molte caratteristiche, relative al font finale unito, come metriche, struttura di codifica e altre, saranno prese da questo font primario.

```cpp
class IFontCharactersMerger : public virtual System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Unisce i font in base alle liste di glifi fornite. Cerca un codice di carattere per ogni glifo fornito e aggiunge il codice di carattere trovato con il glifo corrispondente nel nuovo font risultante. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Unisce i font in base alle liste di codici carattere fornite. Per creare il font risultante desiderato, basta passare i codici dei simboli dei font originali che si desidera includere nel font risultante. I [Glyphs](../../aspose.font.glyphs/) relativi ai codici forniti verranno trovati automaticamente. Ad esempio, se vuoi includere nel font risultante i glifi relativi alle lettere A e B dal primo font e i glifi relativi alle lettere C e D dal secondo font, chiama semplicemente questo metodo così: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, \"NewFont\")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Questa versione del metodo è progettata per i casi in cui si desidera impostare esplicitamente i codici carattere per i glifi nel font risultante. Non è obbligatorio che il codice per il glifo fornito sia incluso nel font originale. Il significato del codice passato è che verrà associato all'identificatore del glifo corrispondente nel font risultante. Pertanto, la regola per elaborare ogni coppia passata tramite il parametro dizionario [code, glyph identifier] è che solo l'identificatore del glifo verrà prelevato dal font originale e poi collegato al codice corrispondente nel font risultante. Può essere utile quando alcuni codici dal primo font confliggono con gli stessi codici dal secondo font. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TtfHelpers](../)
* Library [Aspose.Font for C++](../../)
