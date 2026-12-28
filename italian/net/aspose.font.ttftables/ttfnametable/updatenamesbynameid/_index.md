---
title: "TtfNameTable.UpdateNamesByNameId"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "TtfNameTable method. Seleziona tutti i record relativi alla categoria di stringa logica specificata dal parametro nameId e aggiorna i dati della stringa del campo name in questi record. I campi relativi a platform platformID, Platformspecific encoding ID e Language ID non sono influenzati da questo metodo. Vengono sostituiti solo i dati della stringa name con un nuovo nome. Utilizzare questo metodo con cautela perché sostituirà i nomi originali per tutte le piattaforme e le lingue associate a nameId. Può generare conflitti nei casi in cui i nomi originali avevano valori diversi, poiché l'operazione di sostituzione cambia tutti questi valori con un unico nuovo valore. E questo nuovo valore può presentare incoerenze logiche con alcune piattaforme e lingue. Questo metodo è utile nei casi in cui il nome originale ha una rappresentazione unica per tutte le piattaforme e le lingue, ad esempio quando i dati della stringa name sono in lingua inglese."
type: docs
weight: 100
url: /it/net/aspose.font.ttftables/ttfnametable/updatenamesbynameid/
---
## TtfNameTable.UpdateNamesByNameId method

Seleziona tutti i record relativi alla categoria logica di stringa, specificata dal parametro nameId, e aggiorna il campo nome (dati stringa) in questi record. I campi relativi alla piattaforma (platformID, Platform-specific encoding ID) e alla lingua (Language ID) non sono influenzati da questo metodo. Solo i dati della stringa nome vengono sostituiti con un nuovo nome. Utilizzare questo metodo con cautela, poiché sostituirà i nomi originali per tutte le piattaforme e lingue correlate a nameId. Può generare conflitti nei casi in cui i nomi originali avevano valori diversi, poiché l'operazione di sostituzione cambia tutti questi valori con un unico nuovo valore. E questo nuovo valore può presentare un'incoerenza logica con alcune piattaforme e lingue. Questo metodo è utile nei casi in cui il nome originale ha una rappresentazione unica per tutte le piattaforme e lingue, ad esempio quando i dati della stringa nome sono in lingua inglese.

```csharp
public void UpdateNamesByNameId(NameId nameId, string newName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nameId | NameId | Identificatore del nome, categoria di stringa logica, specificata dall'enumerazione [`NameId`](../../ttfnametable.nameid/) |
| newName | Stringa | Nuovo nome o nuovi dati della stringa |

### Vedi anche

* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


