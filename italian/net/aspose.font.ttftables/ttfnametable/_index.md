---
title: "Classe TtfNameTable"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.TtfTables.TtfNameTable. Rappresenta la tabella dei nomi del file di font TTF"
type: docs
weight: 1220
url: /it/net/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class

Rappresenta la tabella "name" del file di font TTF.

```csharp
public class TtfNameTable : TtfTableBase
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ottiene l'offset dall'inizio di sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Riferimento al repository della tabella TTF. |
| static [Tag](../../aspose.font.ttftables/ttfnametable/tag/) { get; } | Ottiene il tag della tabella. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AddMultiLanguageNames](../../aspose.font.ttftables/ttfnametable/addmultilanguagenames/)(MultiLanguageString, PlatformId, ushort, NameId) | Estrae tutte le stringhe multilingue dall'oggetto *mlNames* passato e crea la struttura NameRecord corrispondente per ogni stringa estratta usando i parametri passati *platformId*, *platformSpecificId* e *nameId*. Il valore per il campo languageID è estratto dall'oggetto *mlNames*. Il nuovo record appena creato viene aggiunto alla tabella. Se viene trovato un record che coincide con quello appena creato per i campi platformID, platformSpecificID, nameID e langugeId, il nuovo record non verrà aggiunto e solo i dati della stringa verranno aggiornati per il record esistente. |
| [AddName](../../aspose.font.ttftables/ttfnametable/addname/)(NameId, PlatformId, int, int, string) | Aggiunge una voce alla tabella. La categoria dei dati stringa da aggiungere è specificata dal parametro *name*. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords)(PlatformId, ushort) | Elimina tutti i record relativi alla piattaforma specificata |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_1)(PlatformId, ushort, NameId) | Elimina tutti i record relativi ai parametri passati |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_2)(PlatformId, ushort, NameId, ushort) | Elimina i record relativi ai parametri specificati |
| [DeleteRecordsByNameId](../../aspose.font.ttftables/ttfnametable/deleterecordsbynameid/)(NameId) | Elimina tutti i record relativi al parametro nameId passato |
| [GetAllNameRecords](../../aspose.font.ttftables/ttfnametable/getallnamerecords/)() | Restituisce tutte le strutture [`NameRecord`](../ttfnametable.namerecord/) dalla tabella |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid)(NameId) | Restituisce un nome per nameId. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_1)(NameId, PlatformId) | Restituisce un nome per nameId utilizzando l'identificatore di piattaforma passato. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_2)(NameId, PlatformId, ushort) | Restituisce un nome come oggetto di tipo [`MultiLanguageString`](../../aspose.font/multilanguagestring/). Il metodo raccoglie tutte le strutture NameRecord che coincidono con i parametri passati nameId, platformId e platformSpecificId e poi costruisce l'oggetto risultante basandosi su questa lista di strutture. |
| [GetNameById](../../aspose.font.ttftables/ttfnametable/getnamebyid/)(NameId) | Restituisce un nome per nameId se trovato, altrimenti null |
| [GetNameRecordsByNameId](../../aspose.font.ttftables/ttfnametable/getnamerecordsbynameid/)(NameId) | Restituisce tutte le strutture [`NameRecord`](../ttfnametable.namerecord/) il cui campo NameId è uguale al valore *nameId* passato. Se non vengono trovati record, verrà restituito un array vuoto. |
| [UpdateName](../../aspose.font.ttftables/ttfnametable/updatename/)(PlatformId, ushort, NameId, ushort, string) | Aggiorna il nome nei record che sono relativi alla piattaforma specificata (combinazione di platformId e platformSpecificId), alla categoria (nameId) e alla lingua (languageId). |
| [UpdateNamesByNameId](../../aspose.font.ttftables/ttfnametable/updatenamesbynameid/)(NameId, string) | Seleziona tutti i record relativi alla categoria logica di stringa, specificata dal parametro nameId, e aggiorna il campo nome (dati stringa) in questi record. I campi relativi alla piattaforma (platformID, Platform-specific encoding ID) e alla lingua (Language ID) non sono influenzati da questo metodo. Solo i dati della stringa nome vengono sostituiti con un nuovo nome. Utilizzare questo metodo con cautela, poiché sostituirà i nomi originali per tutte le piattaforme e lingue correlate a nameId. Può generare conflitti nei casi in cui i nomi originali avevano valori diversi, poiché l'operazione di sostituzione cambia tutti questi valori con un unico nuovo valore. E questo nuovo valore può presentare un'incoerenza logica con alcune piattaforme e lingue. Questo metodo è utile nei casi in cui il nome originale ha una rappresentazione unica per tutte le piattaforme e lingue, ad esempio quando i dati della stringa nome sono in lingua inglese. |

## Altri membri

| Nome | Descrizione |
| --- | --- |
| enum [MacLanguageId](../../aspose.font.ttftables/ttfnametable.maclanguageid) | Enumerazione degli ID lingua della piattaforma Macintosh. |
| enum [MacPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.macplatformspecificid) | Rappresenta l'enumerazione PlatformSpecificId della piattaforma Macintosh. |
| enum [MSLanguageId](../../aspose.font.ttftables/ttfnametable.mslanguageid) | Enumerazione degli ID lingua della piattaforma Microsoft. |
| enum [MSPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.msplatformspecificid) | Rappresenta l'enumerazione PlatformSpecificId della piattaforma Microsoft. |
| enum [NameId](../../aspose.font.ttftables/ttfnametable.nameid) | Rappresenta NameId. |
| class [NameRecord](../../aspose.font.ttftables/ttfnametable.namerecord) | Rappresenta la struttura NameRecord della tabella 'name' |
| enum [PlatformId](../../aspose.font.ttftables/ttfnametable.platformid) | Rappresenta l'enumerazione PlatformId. |
| enum [UnicodePlatformSpecificId](../../aspose.font.ttftables/ttfnametable.unicodeplatformspecificid) | Rappresenta l'enumerazione unicode specifica per la piattaforma. |

### Vedi anche

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


