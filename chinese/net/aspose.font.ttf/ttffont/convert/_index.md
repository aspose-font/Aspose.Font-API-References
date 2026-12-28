---
title: "TtfFont.Convert"
second_title: "Aspose.Font for .NET API 参考"
description: "TtfFont 方法。 将 Font 转换为其他格式"
type: docs
weight: 160
url: /zh/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

将字体转换为其他格式。

```csharp
public override Font Convert(FontType fontType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | FontType | 要转换为的字体格式类型。 |

### 返回值

字体已转换为新格式。

## 备注

注意：现在仅支持 TTF 和 CFF 字体类型。

### 另请参阅

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

使用指定的转换选项将字体转换为其他格式。

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

在限制字符集的情况下将字体转换为其他格式

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | FontType | 要转换为的字体格式类型。 |
| limitingCharacterSet | ICollection`1 | 字符代码的集合，用于确定结果字体中包含哪些字形。传入 null 可在不限制字形集的情况下转换字体。 |

### 返回值

字体已转换为新格式。

## 备注

注意：现在仅支持 TTF 和 CFF 字体类型。

### 另请参阅

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

使用指定的转换选项，将字体转换为另一种格式并限制字符集。

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | FontType | 要转换为的字体格式类型。 |
| limitingCharacterSet | ICollection`1 | 字符代码的集合，用于确定结果字体中包含哪些字形。传入 null 可在不限制字形集的情况下转换字体。 |
| 选项 | ConversionOptions | 控制转换过程的选项。 |

### 返回值

包含已转换字体以及附加的特定于转换的信息（如果可用）的转换结果

### 另请参阅

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


