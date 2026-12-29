---
title: "Classe Aspose::Font::Font"
linktitle: "Font"
second_title: "Aspose.Font per C++"
description: "Classe Aspose::Font::Font. Rappresenta la classe base Font in C++."
type: docs
weight: 400
url: /it/cpp/aspose.font/font/
---
## Font class


Rappresenta la classe base [Font](./).

```cpp
class Font : public virtual Aspose::Font::IFont,
             public Aspose::Font::Glyphs::IGlyphAccessor,
             public Aspose::Font::IFontSaver,
             public Aspose::Font::Licensing::IVentureLicenseTarget
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [Convert](./convert/)(Aspose::Font::FontType) | Converte il [Font](./) in un altro formato. |
| virtual [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) | Converte il font in un altro formato utilizzando le opzioni di conversione specificate. |
| virtual [get_Encoding](./get_encoding/)() | Restituisce la codifica del [Font](./). |
| virtual [get_FontDefinition](./get_fontdefinition/)() | Restituisce la definizione del [Font](./). |
| virtual [get_FontFamily](./get_fontfamily/)() | Ottiene o imposta la famiglia del [Font](./). |
| virtual [get_FontName](./get_fontname/)() | Ottiene o imposta il nome del volto del [Font](./). |
| virtual [get_FontNames](./get_fontnames/)() | Restituisce i nomi del [Font](./). |
| [get_FontSaver](./get_fontsaver/)() override | Restituisce la funzionalità di salvataggio del [Font](./). |
| virtual [get_FontStyle](./get_fontstyle/)() | Restituisce lo stile del [Font](./). Questo è un valore calcolato e rappresentato in tipo generalizzato. |
|  | virtual [get_FontType](./get_fonttype/)() | Restituisce il tipo del [Font](./). |

. |
| [get_GlyphAccessor](./get_glyphaccessor/)() override | Accessor dei glifi del [Font](./). Recupera i glifi e gli identificatori dei glifi. |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | Specificazione del tipo di ID glifo. Per i consumatori che hanno bisogno di conoscere il vero tipo 'bytes[]'. |
| virtual [get_Metrics](./get_metrics/)() | Restituisce le metriche del [Font](./). |
| virtual [get_NumGlyphs](./get_numglyphs/)() | Restituisce il numero di glifi nel [Font](./). |
| virtual [get_PostscriptNames](./get_postscriptnames/)() | Restituisce i nomi PostScript del [Font](./). |
| virtual [get_Style](./get_style/)() | Ottiene o imposta lo stile del [Font](./). Questo è un valore stringa grezzo fornito dal file [Font](./). |
| virtual [GetAllGlyphIds](./getallglyphids/)() | Restituisce tutti gli ID glifo disponibili nel [Font](./). L'ID glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di [Type1](../../aspose.font.type1/) è un nome glifo, istanza della classe ([GlyphStringId](../)). L'ID di TTF è un indice intero, istanza della classe ([GlyphUInt32Id](../)). |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Restituisce il glifo per ID glifo. L'ID glifo è un numero univoco per un glifo, dipendente dal tipo di font. GlyphId è un oggetto derivato. Per esempio: l'ID di [Type1](../../aspose.font.type1/) è un nome glifo, istanza della classe ([GlyphStringId](../)). L'ID di TTF è un indice intero, istanza della classe ([GlyphUInt32Id](../)). |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | Restituisce la rappresentazione dei glifi per il testo. |
| static [Open](./open/)(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) | Apre un font, usando l'oggetto FontDefinition. |
| static [Open](./open/)(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) | Apre un font, usando il tipo di font e la sorgente stream. |
| static [Open](./open/)(Aspose::Font::FontType, const System::String\&) | Apre un font, usando il tipo di font e il nome del file del font. |
| static [Open](./open/)(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) | Apre un font, usando il tipo di font e l'array di byte dei dati del font. |
| [Save](./save/)(const System::SharedPtr\<System::IO::Stream\>\&) override | Salva il [Font](./) nel formato originale. |
| [Save](./save/)(const System::String\&) override | Salva il [Font](./) nel formato originale. |
| [SaveToFormat](./savetoformat/)(const System::SharedPtr\<System::IO::Stream\>\&, FontSavingFormats) override | Salva il [Font](./) nel formato specificato. |
| virtual [set_FontFamily](./set_fontfamily/)(System::String) | Ottiene o imposta la famiglia del [Font](./). |
| virtual [set_FontName](./set_fontname/)(System::String) | Ottiene o imposta il nome del volto del [Font](./). |
| virtual [set_Style](./set_style/)(System::String) | Ottiene o imposta lo stile del [Font](./). Questo è un valore stringa grezzo fornito dal file [Font](./). |
## Vedi anche

* Class [IFont](../ifont/)
* Class [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* Class [IFontSaver](../ifontsaver/)
* Class [IVentureLicenseTarget](../../aspose.font.licensing/iventurelicensetarget/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
