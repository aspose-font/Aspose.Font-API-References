---
title: "Classe NameIndexDataProvider"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.CffDataProviders.NameIndexDataProvider. Dichiarazione della funzionalità per accedere alla struttura CFF Name INDEX"
type: docs
weight: 90
url: /it/net/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class

Dichiara la funzionalità per accedere alla struttura CFF Name INDEX.

```csharp
public abstract class NameIndexDataProvider : ICffIndexDataProvider
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| abstract [Count](../../aspose.font.cffdataproviders/nameindexdataprovider/count/) { get; } | Il numero di oggetti nella struttura CFF INDEX. |
| abstract [Item](../../aspose.font.cffdataproviders/nameindexdataprovider/item/) { get; set; } | Ottiene/imposta il nome del font all'indice specificato. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| abstract [AddName](../../aspose.font.cffdataproviders/nameindexdataprovider/addname/)(string) | Aggiunge un nome di font alla struttura Name INDEX. Utilizzare questo metodo con cautela perché ogni nome di font nella struttura CFF Name INDEX deve avere una struttura DICT corrispondente nell'indice Top DICT secondo la specifica CFF. |
| abstract [GetName](../../aspose.font.cffdataproviders/nameindexdataprovider/getname/)(int) | Ottiene il nome del font all'indice specificato. |
| abstract [GetRawBytes](../../aspose.font.cffdataproviders/nameindexdataprovider/getrawbytes/)() | Ottiene tutti i byte della struttura CFF INDEX. |
| abstract [RemoveName](../../aspose.font.cffdataproviders/nameindexdataprovider/removename/)(int) | Rimuove il nome all'indice specificato. Utilizzare questo metodo con cautela perché ogni nome di font nella struttura CFF Name INDEX deve avere una struttura DICT corrispondente nell'indice Top DICT secondo la specifica CFF. |
| abstract [SetName](../../aspose.font.cffdataproviders/nameindexdataprovider/setname/)(string, int) | Imposta il nome del font all'indice specificato. |

### Vedi anche

* interface [ICffIndexDataProvider](../icffindexdataprovider/)
* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


