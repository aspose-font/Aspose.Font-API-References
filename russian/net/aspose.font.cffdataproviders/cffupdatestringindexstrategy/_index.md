---
title: "Перечисление CffUpdateStringIndexStrategy"
second_title: "Справочник API Aspose.Font для .NET"
description: "Aspose.Font.CffDataProviders.CffUpdateStringIndexStrategy перечисление. Указывает, как добавлять строки в хранилище CFF String INDEX. Когда мы пытаемся добавить строку в CFF String INDEX, может возникнуть ситуация, когда эта строка уже присутствует в String INDEX. Используя параметр SearchForDuplicates, мы можем принудительно выполнить поиск по String INDEX, чтобы определить, присутствует ли строка уже или нет. Этот подход экономит место в структуре String INDEX, но требует больше времени для добавления строки."
type: docs
weight: 70
url: /ru/net/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enumeration

Указывает, как добавлять строки в хранилище CFF String INDEX. При попытке добавить строку в CFF String INDEX может возникнуть ситуация, когда эта строка уже присутствует в String INDEX. Используя параметр SearchForDuplicates, можно принудительно выполнить поиск по String INDEX, чтобы определить, присутствует ли строка уже. Такой подход экономит место в структуре String INDEX, но требует больше времени для добавления строки.

```csharp
public enum CffUpdateStringIndexStrategy
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| SearchForDuplicates | `0` | Указывает, что поиск строки для добавления должен выполняться в структуре String INDEX, чтобы избежать дублирования. |
| AddStringAsIs | `1` | Указывает, что проверка на дублирование не должна выполняться при добавлении строки. Этот подход работает быстрее, но может привести к неэффективному использованию памяти для String INDEX. |

### См. также

* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


