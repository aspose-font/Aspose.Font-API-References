---
title: "TtfNameTable.AddMultiLanguageNames"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод TtfNameTable. Извлекает все многоязычные строки из переданного объекта mlNames и создаёт соответствующую структуру NameRecord для каждой извлечённой строки, используя переданные параметры platformId, platformSpecificId и nameId. Значение поля languageID извлекается из объекта mlNames. Новая только что созданная запись добавляется в таблицу. Если будет найдена запись, совпадающая с только что созданной по полям platformID, platformSpecificID, nameID и langugeId, то новая запись не будет добавлена, а только строковые данные будут обновлены в существующей записи."
type: docs
weight: 10
url: /ru/net/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable.AddMultiLanguageNames method

Извлекает все многоязычные строки из переданного объекта *mlNames* и создает соответствующую структуру NameRecord для каждой извлечённой строки, используя переданные параметры *platformId*, *platformSpecificId* и *nameId*. Значение поля languageID извлекается из объекта *mlNames*. Только что созданная запись добавляется в таблицу. Если будет найдена запись, совпадающая с только что созданной по полям platformID, platformSpecificID, nameID и languageId, то новая запись не будет добавлена, а данные строки будут обновлены в существующей записи.

```csharp
public void AddMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, 
    ushort platformSpecificId, NameId nameId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mlNames | MultiLanguageString | Многоязычная строка |
| platformId | PlatformId | Идентификатор платформы |
| platformSpecificId | UInt16 | Идентификатор кодировки, специфичной для платформы |
| nameId | NameId | Идентификатор имени, логическая строковая категория, указанная перечислением [`NameId`](../../ttfnametable.nameid/) |

### См. также

* class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


