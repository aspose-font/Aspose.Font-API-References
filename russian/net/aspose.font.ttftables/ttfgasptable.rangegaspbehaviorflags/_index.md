---
title: "Перечисление TtfGaspTable.RangeGaspBehaviorFlags"
second_title: "Справочник API Aspose.Font для .NET"
description: "Перечисление Aspose.Font.TtfTables.TtfGaspTableRangeGaspBehaviorFlags. Флаги, описывающие желаемое поведение растеризатора"
type: docs
weight: 1110
url: /ru/net/aspose.font.ttftables/ttfgasptable.rangegaspbehaviorflags/
---
## TtfGaspTable.RangeGaspBehaviorFlags enumeration

Флаги, описывающие желаемое поведение растеризатора.

```csharp
[Flags]
public enum RangeGaspBehaviorFlags : ushort
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| neither | `0` | Необязательно для очень больших размеров, обычно ppem&gt;2048 |
| GASP_GRIDFIT | `1` | Использовать выравнивание по сетке |
| GASP_DOGRAY | `2` | Использовать рендеринг в градациях серого |
| GASP_SYMMETRIC_GRIDFIT | `4` | Использовать выравнивание по сетке с симметричным сглаживанием ClearType. Поддерживается только в версии 1 'gasp' |
| GASP_SYMMETRIC_SMOOTHING | `8` | Использовать сглаживание вдоль нескольких осей с ClearType®. Поддерживается только в версии 1 'gasp' |
| Reserved | `FFF0` | Зарезервированные флаги — установить в 0 |

### См. также

* class [TtfGaspTable](../ttfgasptable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


