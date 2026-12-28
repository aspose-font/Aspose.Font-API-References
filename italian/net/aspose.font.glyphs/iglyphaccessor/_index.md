---
title: "Interfaccia IGlyphAccessor"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Interfaccia Aspose.Font.Glyphs.IGlyphAccessor. Definisce la funzionalità per recuperare gli identificatori di glifi specificati e i glifi."
type: docs
weight: 500
url: /it/net/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor interface

Definisce la funzionalità per recuperare gli identificatori di glyph specificati e i glyph.

```csharp
public interface IGlyphAccessor
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [GlyphIdType](../../aspose.font.glyphs/iglyphaccessor/glyphidtype/) { get; } | Specificazione del tipo di ID del glifo. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetAllGlyphIds](../../aspose.font.glyphs/iglyphaccessor/getallglyphids/)() | Restituisce tutti gli ID dei glifi, disponibili nel Font. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.glyphs/iglyphaccessor/getglyphbyid/)(GlyphId) | Restituisce il glifo per ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di font. GlyphId è un oggetto derivato. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphsForText](../../aspose.font.glyphs/iglyphaccessor/getglyphsfortext/)(string) | Ottieni la rappresentazione dei glifi per il testo. |

### Vedi anche

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


