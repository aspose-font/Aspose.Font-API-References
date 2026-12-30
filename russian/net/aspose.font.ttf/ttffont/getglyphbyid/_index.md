---
title: "TtfFont.GetGlyphById"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод TtfFont. Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF‑шрифта может быть экземпляром класса GlyphStringId или класса GlyphUInt32Id. Адресация глифов по строковому имени поддерживается для TTF‑шрифтов через сопоставление таблицы Post. В случае CFF‑шрифта внутри используются структуры CFF для адресации глифов по имени."
type: docs
weight: 180
url: /ru/net/aspose.font.ttf/ttffont/getglyphbyid/
---
## GetGlyphById(GlyphId) {#getglyphbyid}

Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF‑шрифта может быть экземпляром класса ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)). Адресация глифов по строковому имени поддерживается для TTF‑шрифтов через сопоставление таблицы Post. В случае CFF‑шрифта внутри структуры CFF используются для адресации глифов по имени.

```csharp
public override Glyph GetGlyphById(GlyphId id)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | GlyphId | Идентификатор глифа. |

### Возвращаемое значение

Глиф.

### См. также

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(string) {#getglyphbyid_1}

Возвращает глиф по имени глифа. Адресация глифов по имени (строка) поддерживается для TTF fonts через сопоставление таблицы Post. В случае наличия CFF Font используются структуры CFF для адресации глифов по имени.

```csharp
public Glyph GetGlyphById(string glyphName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| glyphName | String | Идентификатор строкового глифа. |

### Возвращаемое значение

Глиф.

### См. также

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(uint) {#getglyphbyid_2}

Возвращает глиф по идентификатору глифа.

```csharp
public Glyph GetGlyphById(uint id)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | UInt32 | Индекс глифа. |

### Возвращаемое значение

Глиф.

### См. также

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


