---
title: "Font.Convert"
second_title: "Aspose.Font for .NET API 参考"
description: "Font 方法。将字体转换为另一种格式"
type: docs
weight: 160
url: /zh/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

将字体转换为其他格式。

```csharp
public abstract Font Convert(FontType fontType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | FontType | 要转换为的字体格式类型。 |

### 返回值

字体已转换为新格式。

## 备注

注意：现在仅支持 TTF 和 CFF 字体类型。

### 另请参阅

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

使用指定的转换选项将字体转换为其他格式。

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | FontType | 要转换为的字体格式类型。 |
| 选项 | ConversionOptions | 控制转换过程的选项。 |

### 返回值

包含已转换字体以及附加的特定于转换的信息（如果可用）的转换结果。

## 备注

注意：现在仅支持 TTF 和 CFF 字体类型。

### 另请参阅

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


