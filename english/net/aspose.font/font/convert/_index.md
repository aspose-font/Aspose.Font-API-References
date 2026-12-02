---
title: Font.Convert
second_title: Aspose.Font for .NET API Reference
description: Font method. Converts the Font into another format
type: docs
weight: 160
url: /net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

Converts the Font into another format.

```csharp
public abstract Font Convert(FontType fontType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontType | FontType | Font format type to convert into. |

### Return Value

Font converted into new format.

## Remarks

Note: TTF and CFF font types are now supported only.

### See Also

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Converts the font into another format using the specified conversion options.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontType | FontType | Font format type to convert into. |
| options | ConversionOptions | Options that control the conversion process. |

### Return Value

A conversion result containing the converted font and additional conversion-specific information, if available.

## Remarks

Note: TTF and CFF font types are now supported only.

### See Also

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


