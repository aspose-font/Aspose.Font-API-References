---
title: "System::Drawing::CopyPixelOperation 枚举"
linktitle: "CopyPixelOperation"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::CopyPixelOperation 枚举。指定在像素复制操作中，源颜色如何与目标颜色组合，以在 C++ 中产生最终颜色。"
type: docs
weight: 3000
url: /zh/cpp/system.drawing/copypixeloperation/
---
## CopyPixelOperation enum


指定像素复制操作中源颜色如何与目标颜色组合以产生最终颜色。

```cpp
enum class CopyPixelOperation
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NoMirrorBitmap | n/a | 位图未被镜像。 |
| Blackness | 66 | 目标区域使用物理调色板中索引为 0 的颜色进行填充。 |
| NotSourceErase | 1114278 | 源颜色和目标颜色进行 OR 运算，得到的颜色随后被取反。 |
| NotSourceCopy | 3342344 | 源区域被取反后复制到目标区域。 |
| SourceErase | 4457256 | 目标区域的取反颜色与源区域的颜色进行 AND 运算。 |
| DestinationInvert | 5570569 | 目标区域被取反。 |
| PatInvert | 5898313 | 当前在目标设备上下文中选中的画笔颜色与目标颜色进行 XOR 运算。 |
| SourceInvert | 6684742 | 源区域和目标区域的颜色已进行异或运算。 |
| SourceAnd | 8913094 | 源区域和目标区域的颜色已进行与运算。 |
| MergePaint | 12255782 | 反转的源区域的颜色与目标区域的颜色已进行或运算。 |
| MergeCopy | 12583114 | 源区域的颜色与目标设备上下文中选定画笔的颜色已进行与运算。 |
| SourceCopy | 13369376 | 源区域直接复制到目标区域。 |
| SourcePaint | 15597702 | 源区域和目标区域的颜色已进行或运算。 |
| PatCopy | 15728673 | 当前在目标设备上下文中选定的画笔已复制到目标位图。 |
| PatPaint | 16452105 | 目标设备上下文中当前选定的画笔的颜色与反转的源区域的颜色已进行或运算。此操作的结果再与目标区域的颜色进行或运算。 |
| Whiteness | 16711778 | 目标区域通过使用物理调色板中索引为 1 的颜色进行填充。 |
| CaptureBlt | 1073741824 | [Windows](../../system.windows/) 层叠在应用程序窗口之上的窗口会包含在生成的图像中。 |

## 另请参阅

* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
