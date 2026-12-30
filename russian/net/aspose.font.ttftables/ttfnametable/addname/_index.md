---
title: "TtfNameTable.AddName"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод TtfNameTable. Добавляет запись в таблицу. Категория строковых данных для добавления указывается параметром name"
type: docs
weight: 20
url: /ru/net/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable.AddName method

Добавляет запись в таблицу. Категория строковых данных, которую следует добавить, указывается параметром *name*.

```csharp
public void AddName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, 
    string name)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| nameId | NameId | Идентификатор имени, логическая строковая категория, указанная перечислением [`NameId`](../../ttfnametable.nameid/) |
| platformId | PlatformId | Идентификатор платформы |
| platformSpecificId | Int32 | Идентификатор платформенно‑специфичной кодировки. Пожалуйста, используйте значение из одной из следующих перечислений — [`UnicodePlatformSpecificId`](../../ttfnametable.unicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../ttfnametable.msplatformspecificid/). Какое перечисление использовать, определяется контекстом (параметр *platformId*) |
| languageId | Int32 | Идентификатор языка. Пожалуйста, используйте значение из перечислений [`MSLanguageId`](../../ttfnametable.mslanguageid/) или [`MacLanguageId`](../../ttfnametable.maclanguageid/), в зависимости от контекста, определяемого параметром *platformId*. |
| name | String | Фактические строковые данные |

### См. также

* enum [NameId](../../ttfnametable.nameid/)
* enum [PlatformId](../../ttfnametable.platformid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


