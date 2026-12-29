---
title: "TtfNameTable.UpdateName"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo TtfNameTable. Aggiorna il nome nei record relativi alla combinazione di piattaforma specificata da platformId e platformSpecificId, categoria nameId e lingua languageId"
type: docs
weight: 90
url: /it/net/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable.UpdateName method

Aggiorna il nome nei record che sono relativi alla piattaforma specificata (combinazione di platformId e platformSpecificId), alla categoria (nameId) e alla lingua (languageId).

```csharp
public void UpdateName(PlatformId platformId, ushort platformSpecificId, NameId nameId, 
    ushort languageId, string newName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| platformId | PlatformId | Identificatore della piattaforma |
| platformSpecificId | UInt16 | Identificatore di codifica specifico per la piattaforma |
| nameId | NameId | Identificatore del nome, categoria di stringa logica, specificata dall'enumerazione [`NameId`](../../ttfnametable.nameid/) |
| languageId | UInt16 | Identificatore della lingua |
| newName | Stringa | Nuovo nome o nuovi dati della stringa |

### Vedi anche

* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


