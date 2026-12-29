---
title: "Font.Convert"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод Font. Преобразует Font в другой формат"
type: docs
weight: 160
url: /ru/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

Преобразует Font в другой формат.

```csharp
public abstract Font Convert(FontType fontType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | FontType | Тип формата шрифта, в который нужно преобразовать. |

### Возвращаемое значение

Шрифт преобразован в новый формат.

## Примечания

Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

### См. также

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Преобразует font в другой формат, используя указанные параметры конвертации.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


