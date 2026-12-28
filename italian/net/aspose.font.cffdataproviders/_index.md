---
title: "Aspose.Font.CffDataProviders"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Il namespace Aspose.Font.CffDataProviders fornisce classi utilizzate per recuperare e aggiornare i dati da varie strutture CFF"
type: docs
weight: 30
url: /it/net/aspose.font.cffdataproviders/
---
Lo spazio dei nomi **Aspose.Font.CffDataProviders** fornisce classi utilizzate per recuperare e aggiornare dati da varie strutture CFF.

## Classi

| Classe | Descrizione |
| --- | --- |
| [NameIndexDataProvider](./nameindexdataprovider/) | Dichiara la funzionalità per accedere alla struttura CFF Name INDEX. |
| [PrivateDictDataProvider](./privatedictdataprovider/) | Dichiara la funzionalità per leggere/aggiornare la struttura CFF Private DICT. |
| [StringIndexDataProvider](./stringindexdataprovider/) | Dichiara la funzionalità per accedere alla struttura CFF String INDEX. |
| [TopDictDataProvider](./topdictdataprovider/) | Dichiara la funzionalità per leggere/aggiornare la struttura CFF Top DICT. |
## Interfacce

| Interfaccia | Descrizione |
| --- | --- |
| [ICffIndexDataProvider](./icffindexdataprovider/) | Interfaccia di base per accedere alle strutture INDEX dei font CFF. |
## Enumerazione

| Enumerazione | Descrizione |
| --- | --- |
| [CffIndexProviderType](./cffindexprovidertype/) | Specifica le strutture INDEX supportate dalla famiglia di interfacce del provider di indice. |
| [CffUpdateStringIndexStrategy](./cffupdatestringindexstrategy/) | Specifica come aggiungere stringhe allo storage CFF String INDEX. Quando proviamo ad aggiungere una stringa al CFF String INDEX, può verificarsi la situazione in cui questa stringa è già presente nello String INDEX. Utilizzando l'opzione SearchForDuplicates possiamo forzare la ricerca nello String INDEX per rilevare se questa stringa è già presente o meno. Questo approccio salva spazio nella struttura String INDEX, ma richiede più tempo per aggiungere la stringa. |


