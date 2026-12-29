---
title: "TtfNameTable.AddMultiLanguageNames"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo TtfNameTable. Estrae tutte le stringhe multilingue dall'oggetto mlNames passato e crea la struttura NameRecord corrispondente per ogni stringa estratta utilizzando i parametri passati platformId, platformSpecificId e nameId. Il valore per il campo languageID viene estratto dall'oggetto mlNames. Il nuovo record appena creato viene aggiunto alla tabella. Se viene trovato un record che coincide con quello appena creato per i campi platformID, platformSpecificID, nameID e langugeId, il nuovo record non verrà aggiunto e solo i dati della stringa verranno aggiornati per il record esistente."
type: docs
weight: 10
url: /it/net/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable.AddMultiLanguageNames method

Estrae tutte le stringhe multilingue dall'oggetto *mlNames* passato e crea la struttura NameRecord corrispondente per ogni stringa estratta usando i parametri passati *platformId*, *platformSpecificId* e *nameId*. Il valore per il campo languageID è estratto dall'oggetto *mlNames*. Il nuovo record appena creato viene aggiunto alla tabella. Se viene trovato un record che coincide con quello appena creato per i campi platformID, platformSpecificID, nameID e langugeId, il nuovo record non verrà aggiunto e solo i dati della stringa verranno aggiornati per il record esistente.

```csharp
public void AddMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, 
    ushort platformSpecificId, NameId nameId)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| mlNames | MultiLanguageString | Stringa multilingue |
| platformId | PlatformId | Identificatore della piattaforma |
| platformSpecificId | UInt16 | Identificatore di codifica specifico per la piattaforma |
| nameId | NameId | Identificatore del nome, categoria di stringa logica, specificata dall'enumerazione [`NameId`](../../ttfnametable.nameid/) |

### Vedi anche

* class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


