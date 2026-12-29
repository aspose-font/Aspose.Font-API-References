---
title: "Klasse NameIndexDataProvider"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.CffDataProviders.NameIndexDataProvider Klasse. Deklariert Funktionalität zum Zugriff auf die CFF Name INDEX-Struktur"
type: docs
weight: 90
url: /de/net/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class

Deklariert Funktionalität zum Zugriff auf die CFF Name INDEX-Struktur.

```csharp
public abstract class NameIndexDataProvider : ICffIndexDataProvider
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| abstract [Count](../../aspose.font.cffdataproviders/nameindexdataprovider/count/) { get; } | Die Anzahl der Objekte in der CFF INDEX-Struktur. |
| abstract [Item](../../aspose.font.cffdataproviders/nameindexdataprovider/item/) { get; set; } | Liest/legt den Schriftartnamen am angegebenen Index fest. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| abstract [AddName](../../aspose.font.cffdataproviders/nameindexdataprovider/addname/)(string) | Fügt einen Schriftartnamen zur Name INDEX-Struktur hinzu. Verwenden Sie diese Methode mit Vorsicht, da jeder Schriftartname in der CFF Name INDEX-Struktur gemäß der CFF-Spezifikation eine entsprechende DICT-Struktur im Top DICT-Index haben muss. |
| abstract [GetName](../../aspose.font.cffdataproviders/nameindexdataprovider/getname/)(int) | Liest den Namen der Schriftart am angegebenen Index. |
| abstract [GetRawBytes](../../aspose.font.cffdataproviders/nameindexdataprovider/getrawbytes/)() | Liest alle Bytes der CFF INDEX-Struktur. |
| abstract [RemoveName](../../aspose.font.cffdataproviders/nameindexdataprovider/removename/)(int) | Entfernt den Namen am angegebenen Index. Verwenden Sie diese Methode mit Vorsicht, da jeder Schriftartname in der CFF Name INDEX-Struktur gemäß der CFF-Spezifikation eine entsprechende DICT-Struktur im Top DICT-Index haben muss. |
| abstract [SetName](../../aspose.font.cffdataproviders/nameindexdataprovider/setname/)(string, int) | Setzt den Schriftartnamen am angegebenen Index. |

### Siehe auch

* interface [ICffIndexDataProvider](../icffindexdataprovider/)
* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


