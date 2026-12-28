---
title: "TtfFont.GetGlyphComponentsById"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo TtfFont. Ottiene un glifo tramite l'identificatore di glifo fornito e riempie la lista di identificatori di glifo passata con i componenti di questo glifo. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di font. L'ID del glifo di un font TTF può essere un'istanza della classe GlyphStringId o della classe GlyphUInt32Id. È supportato l'indirizzamento dei glifi per nome stringa nei font TTF tramite la mappatura della tabella Post. Nel caso di un font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome."
type: docs
weight: 190
url: /it/net/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## GetGlyphComponentsById(GlyphId, GlyphIdList) {#getglyphcomponentsbyid}

Ottiene un glifo tramite l'identificatore di glifo fornito e riempie la lista di identificatori di glifo passata con i componenti di questo glifo. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di font. L'ID del glifo di un font TTF può essere un'istanza della classe ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)). È supportato l'indirizzamento dei glifi per nome (stringa) nei font TTF tramite la mappatura della tabella Post. Nel caso di un font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome.

```csharp
public virtual void GetGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | GlyphId | ID glifo. |
| componentsToPopulate | GlyphIdList | Elenco di identificatori di glifo da riempire. |

## Osservazioni

È necessario passare una collezione vuota componentsToPopulate che conterrà l'elenco degli ID dei componenti del glifo.

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(string, GlyphIdList) {#getglyphcomponentsbyid_1}

Recupera un glifo per il nome glifo fornito e riempie la lista di identificatori di glifo fornita con i componenti di questo glifo.

```csharp
public void GetGlyphComponentsById(string glyphName, GlyphIdList componentsToPopulate)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| glyphName | Stringa | Nome del glifo. |
| componentsToPopulate | GlyphIdList | Elenco di identificatori di glifo da riempire. |

## Osservazioni

È necessario passare una collezione vuota componentsToPopulate che conterrà l'elenco degli ID dei componenti del glifo.

### Vedi anche

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(uint, GlyphIdList) {#getglyphcomponentsbyid_2}

Recupera un glifo per l'indice glifo fornito e riempie la lista di identificatori di glifo fornita con i componenti di questo glifo.

```csharp
public void GetGlyphComponentsById(uint id, GlyphIdList componentsToPopulate)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | UInt32 | Indice del glifo. |
| componentsToPopulate | GlyphIdList | Elenco di identificatori di glifo da riempire. |

## Osservazioni

È necessario passare una collezione vuota componentsToPopulate che conterrà l'elenco degli ID dei componenti del glifo.

### Vedi anche

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


