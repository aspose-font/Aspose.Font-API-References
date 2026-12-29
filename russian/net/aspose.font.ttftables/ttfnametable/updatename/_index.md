---
title: "TtfNameTable.UpdateName"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод TtfNameTable. Обновляет имя в записях, связанных с указанной комбинацией платформы platformId и platformSpecificId, категории nameId и языка languageId"
type: docs
weight: 90
url: /ru/net/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable.UpdateName method

Обновляет имя в записи(ях), связанных с указанной платформой (комбинация platformId и platformSpecificId), категорией (nameId) и языком (languageId).

```csharp
public void UpdateName(PlatformId platformId, ushort platformSpecificId, NameId nameId, 
    ushort languageId, string newName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| platformId | PlatformId | Идентификатор платформы |
| platformSpecificId | UInt16 | Идентификатор кодировки, специфичной для платформы |
| nameId | NameId | Идентификатор имени, логическая строковая категория, указанная перечислением [`NameId`](../../ttfnametable.nameid/) |
| languageId | UInt16 | Идентификатор языка |
| newName | String | Новое имя или новые строковые данные |

### См. также

* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


