---
title: "Aspose.Font.CffDataProviders"
second_title: "Aspose.Font för .NET API-referens"
description: "Namnområdet Aspose.Font.CffDataProviders tillhandahåller klasser som används för att hämta och uppdatera data från olika CFF-strukturer."
type: docs
weight: 30
url: /sv/net/aspose.font.cffdataproviders/
---
Namnområdet **Aspose.Font.CffDataProviders** tillhandahåller klasser som används för att hämta och uppdatera data från olika CFF-strukturer.

## Klasser

| Klass | Beskrivning |
| --- | --- |
| [NameIndexDataProvider](./nameindexdataprovider/) | Deklarerar funktionalitet för att komma åt CFF Name INDEX-strukturen. |
| [PrivateDictDataProvider](./privatedictdataprovider/) | Deklarerar funktionalitet för att läsa/uppdatera CFF Private DICT-strukturen. |
| [StringIndexDataProvider](./stringindexdataprovider/) | Deklarerar funktionalitet för att komma åt CFF String INDEX-strukturen. |
| [TopDictDataProvider](./topdictdataprovider/) | Deklarerar funktionalitet för att läsa/uppdatera CFF Top DICT-strukturen. |
## Gränssnitt

| Gränssnitt | Beskrivning |
| --- | --- |
| [ICffIndexDataProvider](./icffindexdataprovider/) | Grundläggande gränssnitt för att komma åt INDEX-strukturer i CFF-typsnitt. |
## Uppräkning

| Uppräkning | Beskrivning |
| --- | --- |
| [CffIndexProviderType](./cffindexprovidertype/) | Anger INDEX-strukturer som stöds av indexleverantörens gränssnittsfamilj. |
| [CffUpdateStringIndexStrategy](./cffupdatestringindexstrategy/) | Anger hur man lägger till strängar i CFF String INDEX-lagring. När vi försöker lägga till en sträng i CFF String INDEX kan det uppstå en situation där denna sträng redan finns i String INDEX. Genom att använda alternativet SearchForDuplicates kan vi tvinga en sökning i String INDEX för att upptäcka om strängen redan finns eller inte. Detta tillvägagångssätt sparar utrymme i String INDEX-strukturen, men kräver mer tid för att lägga till strängen. |


