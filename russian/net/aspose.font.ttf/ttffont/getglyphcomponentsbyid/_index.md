---
title: "TtfFont.GetGlyphComponentsById"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод TtfFont. Получает глиф по переданному идентификатору глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF‑шрифта может быть экземпляром класса GlyphStringId или класса GlyphUInt32Id. Адресация глифов по строковому имени поддерживается для TTF‑шрифтов через сопоставление таблицы Post. В случае CFF‑шрифта внутри используются структуры CFF для адресации глифов по имени."
type: docs
weight: 190
url: /ru/net/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## GetGlyphComponentsById(GlyphId, GlyphIdList) {#getglyphcomponentsbyid}

Получает глиф по переданному идентификатору глифа и заполняет переданный список идентификаторов глифов его компонентами. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF‑шрифта может быть экземпляром класса ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)). Адресация глифов по строковому имени поддерживается для TTF‑шрифтов через сопоставление таблицы Post. В случае CFF‑шрифта внутри используются структуры CFF для адресации глифов по имени.

```csharp
public virtual void GetGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | GlyphId | Идентификатор глифа. |
| componentsToPopulate | GlyphIdList | Список идентификаторов глифов для заполнения. |

## Примечания

Необходимо передать пустую коллекцию componentsToPopulate, которая будет содержать список идентификаторов компонентов глифа.

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(string, GlyphIdList) {#getglyphcomponentsbyid_1}

Получает глиф по переданному имени глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа.

```csharp
public void GetGlyphComponentsById(string glyphName, GlyphIdList componentsToPopulate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| glyphName | String | Имя глифа. |
| componentsToPopulate | GlyphIdList | Список идентификаторов глифов для заполнения. |

## Примечания

Необходимо передать пустую коллекцию componentsToPopulate, которая будет содержать список идентификаторов компонентов глифа.

### См. также

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(uint, GlyphIdList) {#getglyphcomponentsbyid_2}

Получает глиф по переданному индексу глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа.

```csharp
public void GetGlyphComponentsById(uint id, GlyphIdList componentsToPopulate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | UInt32 | Индекс глифа. |
| componentsToPopulate | GlyphIdList | Список идентификаторов глифов для заполнения. |

## Примечания

Необходимо передать пустую коллекцию componentsToPopulate, которая будет содержать список идентификаторов компонентов глифа.

### См. также

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


