---
title: "Klass NameIndexDataProvider"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.CffDataProviders.NameIndexDataProvider-klass. Deklarerar funktionalitet för att komma åt CFF Name INDEX-struktur"
type: docs
weight: 90
url: /sv/net/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class

Deklarerar funktionalitet för att komma åt CFF Name INDEX-strukturen.

```csharp
public abstract class NameIndexDataProvider : ICffIndexDataProvider
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| abstract [Count](../../aspose.font.cffdataproviders/nameindexdataprovider/count/) { get; } | Antalet objekt i CFF INDEX-strukturen. |
| abstract [Item](../../aspose.font.cffdataproviders/nameindexdataprovider/item/) { get; set; } | Hämtar/sätter teckensnittets namn på det angivna indexet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| abstract [AddName](../../aspose.font.cffdataproviders/nameindexdataprovider/addname/)(string) | Lägger till ett teckensnittsnamn i Name INDEX-strukturen. Använd denna metod med försiktighet eftersom varje teckensnittsnamn i CFF Name INDEX-strukturen måste ha en motsvarande DICT-struktur i Top DICT-indexet enligt CFF-specifikationen. |
| abstract [GetName](../../aspose.font.cffdataproviders/nameindexdataprovider/getname/)(int) | Hämtar teckensnittets namn på det angivna indexet. |
| abstract [GetRawBytes](../../aspose.font.cffdataproviders/nameindexdataprovider/getrawbytes/)() | Hämtar alla byte i CFF INDEX-strukturen. |
| abstract [RemoveName](../../aspose.font.cffdataproviders/nameindexdataprovider/removename/)(int) | Tar bort namnet på det angivna indexet. Använd denna metod med försiktighet eftersom varje teckensnittsnamn i CFF Name INDEX-strukturen måste ha en motsvarande DICT-struktur i Top DICT-indexet enligt CFF-specifikationen. |
| abstract [SetName](../../aspose.font.cffdataproviders/nameindexdataprovider/setname/)(string, int) | Sätter teckensnittets namn på det angivna indexet. |

### Se även

* interface [ICffIndexDataProvider](../icffindexdataprovider/)
* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


