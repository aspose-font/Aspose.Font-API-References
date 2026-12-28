---
title: "Класс NameIndexDataProvider"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.CffDataProviders.NameIndexDataProvider. Объявляет функциональность для доступа к структуре CFF Name INDEX"
type: docs
weight: 90
url: /ru/net/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class

Объявляет функциональность доступа к структуре CFF Name INDEX.

```csharp
public abstract class NameIndexDataProvider : ICffIndexDataProvider
```

## Свойства

| Имя | Описание |
| --- | --- |
| abstract [Count](../../aspose.font.cffdataproviders/nameindexdataprovider/count/) { get; } | Количество объектов в структуре CFF INDEX. |
| abstract [Item](../../aspose.font.cffdataproviders/nameindexdataprovider/item/) { get; set; } | Получает/устанавливает имя шрифта по указанному индексу. |

## Методы

| Имя | Описание |
| --- | --- |
| abstract [AddName](../../aspose.font.cffdataproviders/nameindexdataprovider/addname/)(string) | Добавляет имя шрифта в структуру Name INDEX. Используйте этот метод с осторожностью, поскольку каждое имя шрифта в структуре CFF Name INDEX должно иметь соответствующую структуру DICT в индексе Top DICT согласно спецификации CFF. |
| abstract [GetName](../../aspose.font.cffdataproviders/nameindexdataprovider/getname/)(int) | Получает имя шрифта по указанному индексу. |
| abstract [GetRawBytes](../../aspose.font.cffdataproviders/nameindexdataprovider/getrawbytes/)() | Получает все байты структуры CFF INDEX. |
| abstract [RemoveName](../../aspose.font.cffdataproviders/nameindexdataprovider/removename/)(int) | Удаляет имя по указанному индексу. Используйте этот метод с осторожностью, поскольку каждое имя шрифта в структуре CFF Name INDEX должно иметь соответствующую структуру DICT в индексе Top DICT согласно спецификации CFF. |
| abstract [SetName](../../aspose.font.cffdataproviders/nameindexdataprovider/setname/)(string, int) | Устанавливает имя шрифта по указанному индексу. |

### См. также

* interface [ICffIndexDataProvider](../icffindexdataprovider/)
* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


