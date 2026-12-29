---
title: "Перечисление TtfStatTable.AxisValueTableFlags"
second_title: "Справочник API Aspose.Font для .NET"
description: "Перечисление Aspose.Font.TtfTables.TtfStatTableAxisValueTableFlags. Указывает флаги таблицы значений осей"
type: docs
weight: 1380
url: /ru/net/aspose.font.ttftables/ttfstattable.axisvaluetableflags/
---
## TtfStatTable.AxisValueTableFlags enumeration

Указывает флаги таблицы значений осей

```csharp
[Flags]
public enum AxisValueTableFlags : ushort
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| OlderSiblingFontAttribute | `1` | Если установлен, эта таблица значений осей предоставляет информацию о значениях осей, применимую к другим шрифтам в той же семейства шрифтов. Это используется, если другие шрифты были выпущены ранее и не включали информацию о значениях для некоторой оси. Если более новые версии этих шрифтов включают эту информацию сами и присутствуют, то эта таблица игнорируется. |
| ElidableAxisValueName | `2` | Если установлен, это указывает, что значение оси представляет «нормальное» значение для оси и может быть опущено при составлении строк имен. |
| Reserved | `FFFC` | Зарезервировано для будущего использования |

### См. также

* class [TtfStatTable](../ttfstattable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


