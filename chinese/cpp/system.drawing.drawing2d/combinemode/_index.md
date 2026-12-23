---
title: "System::Drawing::Drawing2D::CombineMode 枚举"
linktitle: "CombineMode"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::Drawing2D::CombineMode 枚举。指定在 C++ 中如何组合裁剪区域。"
type: docs
weight: 1400
url: /zh/cpp/system.drawing.drawing2d/combinemode/
---
## CombineMode enum


指定剪裁区域的组合方式。

```cpp
enum class CombineMode
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Replace | 0 | 一个裁剪区域被另一个裁剪区域替换。 |
| Intersect | 1 | 两个裁剪区域通过取它们的交集进行组合。 |
| Union | 2 | 两个裁剪区域通过取它们的并集进行组合。 |
| Xor | 3 | 两个裁剪区域通过仅取被其中一个区域包围而不是两个区域共同包围的面积进行组合。 |
| Exclude | 4 | 两个裁剪区域通过取第一个区域中不与第二个相交的面积进行组合。 |
| Complement | 5 | 两个裁剪区域通过取第二个区域中不与第一个相交的面积进行组合。 |

## 另请参阅

* Namespace [System::Drawing::Drawing2D](../)
* Library [Aspose.Font for C++](../../)
