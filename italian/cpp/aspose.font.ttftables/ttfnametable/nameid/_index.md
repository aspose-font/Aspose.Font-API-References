---
title: "Aspose::Font::TtfTables::TtfNameTable::NameId enum"
linktitle: "NameId"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::TtfTables::TtfNameTable::NameId enum. Rappresenta NameId in C++."
type: docs
weight: 1600
url: /it/cpp/aspose.font.ttftables/ttfnametable/nameid/
---
## NameId enum


Rappresenta [NameId](./).

```cpp
enum class NameId : uint16_t
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| CopyrightNotice | 0 | 0 Avviso di copyright. |
| FontFamily | 1 | 1 [Font](../../../aspose.font/font/) Famiglia. Questa stringa è il nome della famiglia [Font](../../../aspose.font/font/) che l'utente vede sulle piattaforme Macintosh. |
| FontSubfamily | 2 | 2 [Font](../../../aspose.font/font/) Sottofamiglia. Questa stringa è la famiglia [Font](../../../aspose.font/font/) che l'utente vede sulle piattaforme Macintosh. |
| UniqueFontId | 3 | 3 Identificazione unica della sottofamiglia (specifica Apple). 3 Identificatore unico [Font](../../../aspose.font/font/) (specifica MS). |
| FullName | 4 | 4 Nome completo del [Font](../../../aspose.font/font/). |
| Version | 5 | 5 Versione della tabella dei nomi. |
| PostScriptName | 6 | 6 Nome PostScript del [Font](../../../aspose.font/font/). Nota: Un [Font](../../../aspose.font/font/) può avere un solo nome PostScript e quel nome deve essere ASCII. |
| TrademarkNotice | 7 | 7 Avviso di marchio. |
| ManufacturerName | 8 | 8 Nome del produttore. |
| DesignerName | 9 | 9 Designer; nome del designer del carattere. |
| Descrizione | 10 | 10 Descrizione; descrizione del carattere. Può contenere informazioni di revisione, raccomandazioni d'uso, storia, caratteristiche, ecc. |
| UrlVendor | 11 | 11 URL del fornitore del [Font](../../../aspose.font/font/) (con protocollo, ad es., [http://](http://), [ftp://](ftp://)). Se un numero di serie unico è incorporato nell'URL, può essere usato per registrare il [Font](../../../aspose.font/font/). |
| UrlDesigner | 12 | 12 URL del designer del [Font](../../../aspose.font/font/) (con protocollo, ad es., [http://](http://), [ftp://](ftp://)) |
| LicenseDescription | 13 | 13 Descrizione della [License](../../../aspose.font/license/); descrizione di come il [Font](../../../aspose.font/font/) può essere usato legalmente, o diversi scenari di esempio per l'uso con licenza. Questo campo dovrebbe essere scritto in linguaggio semplice, non in gergo legale. |
| LicenseInfoUrl | 14 | 14 URL delle informazioni della [License](../../../aspose.font/license/), dove è possibile trovare ulteriori informazioni sulla licenza. |
| PreferredFamily | 16 | 15 Riservato 16 Famiglia Preferita (solo Windows); In Windows, il nome della Famiglia è visualizzato nel menu del [Font](../../../aspose.font/font/); il nome della Sottoclasse è presentato come nome dello Stile. Per ragioni storiche, le famiglie di [Font](../../../aspose.font/font/) contenevano al massimo quattro stili, ma i designer di [Font](../../../aspose.font/font/) possono raggruppare più di quattro caratteri in una singola famiglia. Gli ID Famiglia Preferita e Sottoclasse Preferita consentono ai designer di [Font](../../../aspose.font/font/) di includere i raggruppamenti di famiglia/sottoclasse preferiti. Questi ID sono presenti solo se differenti dagli ID 1 e 2. |
| PreferredSubfamily | 17 | 17 Sottoclasse Preferita (solo Windows); In Windows, il nome della Famiglia è visualizzato nel menu del [Font](../../../aspose.font/font/); il nome della Sottoclasse è presentato come nome dello Stile. Per ragioni storiche, le famiglie di [Font](../../../aspose.font/font/) contenevano al massimo quattro stili, ma i designer di [Font](../../../aspose.font/font/) possono raggruppare più di quattro caratteri in una singola famiglia. Gli ID Famiglia Preferita e Sottoclasse Preferita consentono ai designer di [Font](../../../aspose.font/font/) di includere i raggruppamenti di famiglia/sottoclasse preferiti. Questi ID sono presenti solo se differenti dagli ID 1 e 2. |
| CompatibleFull | 18 | 18 Compatibile Completo (solo Macintosh); Su Macintosh, il nome del menu è costruito usando la risorsa del [Font](../../../aspose.font/font/). Questo di solito corrisponde al Nome Completo. Se vuoi che il nome del [Font](../../../aspose.font/font/) appaia diverso dal Nome Completo, puoi inserire il Nome Compatibile Completo nell'ID 18. Questo nome non è usato dal Mac OS stesso, ma può essere usato dagli sviluppatori di applicazioni (ad es., Adobe). |
| SampleText | 19 | 19 Testo di esempio. Può essere il nome del [Font](../../../aspose.font/font/), o qualsiasi altro testo che il designer ritiene sia il miglior esempio per mostrare l'aspetto del [Font](../../../aspose.font/font/). |
| PostScriptCID | 20 | La sua presenza in un font indica che il nameID 6 contiene un nome di font PostScript destinato a essere usato con l'invocazione “composefont” per attivare il font in un interprete PostScript. |
| WwsFamilyName | 21 | Utilizzato per fornire un nome di famiglia conforme al modello WWS nel caso in cui le voci per gli ID 16 e 17 non siano conformi al modello WWS. |
| WwsSubfamilyName | 22 | Usato in combinazione con l'ID 21, questo ID fornisce un nome di sottoclasse conforme al modello WWS (che riflette solo gli attributi di peso, larghezza e inclinazione) nel caso in cui le voci per gli ID 16 e 17 non siano conformi al modello WWS. |
| LightBackground | 23 | Questo ID, se usato nell'Array delle Etichette della Palette della tabella CPAL, specifica che la palette di colori corrispondente nella tabella CPAL è appropriata per l'uso con il font quando viene visualizzato su uno sfondo chiaro come il bianco. |
| DarkBackground | 24 | Questo ID, se usato nell'Array delle Etichette della Palette della tabella CPAL, specifica che la palette di colori corrispondente nella tabella CPAL è appropriata per l'uso con il font quando viene visualizzato su uno sfondo scuro come il nero. |
| VariationsPostScriptNamePrefix | 25 | Se presente in un font variabile, può essere usato come prefisso della famiglia nella generazione del nome PostScript per l'algoritmo dei font a variazione. |

## Vedi anche

* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
