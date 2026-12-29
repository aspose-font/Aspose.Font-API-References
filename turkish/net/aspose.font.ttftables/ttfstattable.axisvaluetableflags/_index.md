---
title: "Enum TtfStatTable.AxisValueTableFlags"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfStatTableAxisValueTableFlags enum. Eksen değer tablosu bayraklarını belirtir"
type: docs
weight: 1380
url: /tr/net/aspose.font.ttftables/ttfstattable.axisvaluetableflags/
---
## TtfStatTable.AxisValueTableFlags enumeration

Eksen değer tablosu bayraklarını belirtir

```csharp
[Flags]
public enum AxisValueTableFlags : ushort
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| OlderSiblingFontAttribute | `1` | Ayarlanırsa, bu eksen değer tablosu aynı font ailesindeki diğer fontlara uygulanabilir eksen değeri bilgisi sağlar. Bu, diğer fontlar daha önce yayınlanmış ve bazı eksenler için değer bilgisi içermiyorsa kullanılır. Diğer fontların daha yeni sürümleri bu bilgiyi kendileri içeriyorsa ve mevcutsa, bu tablo yok sayılır. |
| ElidableAxisValueName | `2` | Ayarlanırsa, eksen değerinin eksen için “normal” değeri temsil ettiğini gösterir ve ad dizeleri oluşturulurken atlanabilir. |
| Reserved | `FFFC` | Gelecek kullanım için ayrılmıştır |

### Ayrıca Bakınız

* class [TtfStatTable](../ttfstattable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


