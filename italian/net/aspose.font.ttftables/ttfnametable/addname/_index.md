---
title: "TtfNameTable.AddName"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo TtfNameTable. Aggiunge una voce nella tabella. La categoria dei dati della stringa da aggiungere è specificata dal parametro name"
type: docs
weight: 20
url: /it/net/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable.AddName method

Aggiunge una voce alla tabella. La categoria dei dati stringa da aggiungere è specificata dal parametro *name*.

```csharp
public void AddName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, 
    string name)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nameId | NameId | Identificatore del nome, categoria di stringa logica, specificata dall'enumerazione [`NameId`](../../ttfnametable.nameid/) |
| platformId | PlatformId | Identificatore della piattaforma |
| platformSpecificId | Int32 | Identificatore di codifica specifica della piattaforma. Si prega di utilizzare un valore da una delle seguenti enumerazioni - [`UnicodePlatformSpecificId`](../../ttfnametable.unicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../ttfnametable.msplatformspecificid/). L'enumerazione da utilizzare è definita dal contesto (parametro *platformId*) |
| languageId | Int32 | Identificatore della lingua. Si prega di utilizzare un valore dalle enumerazioni [`MSLanguageId`](../../ttfnametable.mslanguageid/) o [`MacLanguageId`](../../ttfnametable.maclanguageid/) a seconda del contesto, definito dal parametro *platformId*. |
| name | Stringa | Dati di stringa effettivi |

### Vedi anche

* enum [NameId](../../ttfnametable.nameid/)
* enum [PlatformId](../../ttfnametable.platformid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


