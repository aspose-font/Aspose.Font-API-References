---
title: TtfFont.Convert
second_title: Aspose.Font for .NET API Reference
description: TtfFont method. Converts the Font into another format
type: docs
weight: 160
url: /net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

Converts the Font into another format.

```csharp
public override Font Convert(FontType fontType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontType | FontType | Font format type to convert into. |

### Return Value

Font converted into new format.

## Remarks

Note: TTF and CFF font types are now supported only.

### See Also

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Converts the font into another format using the specified conversion options.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

Converts the Font into another format with limiting character set

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontType | FontType | Font format type to convert into. |
| limitingCharacterSet | ICollection`1 | A collection of character codes that determines which glyphs are included in the resulting font. Pass null to convert the font without restricting the glyph set. |

### Return Value

Font converted into new format.

## Remarks

Note: TTF and CFF font types are now supported only.

### See Also

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

Converts the font into another format with limiting character set using the specified conversion options.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontType | FontType | Font format type to convert into. |
| limitingCharacterSet | ICollection`1 | A collection of character codes that determines which glyphs are included in the resulting font. Pass null to convert the font without restricting the glyph set. |
| options | ConversionOptions | Options that control the conversion process. |

### Return Value

A conversion result containing the converted font and additional conversion-specific information, if available

### See Also

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


