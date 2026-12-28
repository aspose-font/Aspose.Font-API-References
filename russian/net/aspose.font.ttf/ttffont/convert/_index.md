---
title: "TtfFont.Convert"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод TtfFont. Преобразует Font в другой формат"
type: docs
weight: 160
url: /ru/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

Преобразует Font в другой формат.

```csharp
public override Font Convert(FontType fontType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | FontType | Тип формата шрифта, в который нужно преобразовать. |

### Возвращаемое значение

Шрифт преобразован в новый формат.

## Примечания

Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

### См. также

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Преобразует font в другой формат, используя указанные параметры конвертации.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | FontType | Тип формата шрифта, в который нужно преобразовать. |
| options | ConversionOptions | Параметры, управляющие процессом преобразования. |

### Возвращаемое значение

Результат преобразования, содержащий преобразованный шрифт и дополнительную информацию, специфичную для преобразования, если она доступна.

## Примечания

Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

### См. также

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

Преобразует Font в другой формат с ограниченным набором символов

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | FontType | Тип формата шрифта, в который нужно преобразовать. |
| limitingCharacterSet | ICollection`1 | Коллекция кодов символов, определяющая, какие глифы включены в результирующий шрифт. Передайте null, чтобы преобразовать шрифт без ограничения набора глифов. |

### Возвращаемое значение

Шрифт преобразован в новый формат.

## Примечания

Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

### См. также

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

Преобразует font в другой формат с ограниченным набором символов, используя указанные параметры конвертации.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | FontType | Тип формата шрифта, в который нужно преобразовать. |
| limitingCharacterSet | ICollection`1 | Коллекция кодов символов, определяющая, какие глифы включены в результирующий шрифт. Передайте null, чтобы преобразовать шрифт без ограничения набора глифов. |
| options | ConversionOptions | Параметры, управляющие процессом преобразования. |

### Возвращаемое значение

Результат преобразования, содержащий преобразованный шрифт и дополнительную информацию, специфичную для преобразования, если она доступна

### См. также

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


