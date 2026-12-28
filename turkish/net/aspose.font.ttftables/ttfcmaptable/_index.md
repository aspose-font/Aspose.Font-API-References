---
title: "Sınıf TtfCMapTable"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfCMapTable sınıfı. TTF Yazı Tipi dosyasının cmap tablosunu temsil eder"
type: docs
weight: 1040
url: /tr/net/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class

TTF Yazı tipi dosyasının "cmap" tablosunu temsil eder.

```csharp
public class TtfCMapTable : TtfTableBase
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | sfnt'nin başlangıcından ofseti alır. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | TTF tablo deposuna referans. |
| static [Tag](../../aspose.font.ttftables/ttfcmaptable/tag/) { get; } | Tablo etiketini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [FindUnicodeTable](../../aspose.font.ttftables/ttfcmaptable/findunicodetable/)() | Unicode CMap'i arar ve döndürür. ucs-4 CMap mevcutsa önce onu döndürür; aksi takdirde bulabildiği herhangi bir unicode cmap'i döndürür. |
| [GetAllSubtables](../../aspose.font.ttftables/ttfcmaptable/getallsubtables/)() | CMap tablosundaki tüm alt tabloları döndürür. |
| [GetPlatformTables](../../aspose.font.ttftables/ttfcmaptable/getplatformtables/)(ushort, ushort) | planformId ve platformSpecificId için CMap alt tablolarını döndürür. |

## Diğer Üyeler

| Ad | Açıklama |
| --- | --- |
| abstract class [TtfCMapSubtableDescription](../../aspose.font.ttftables/ttfcmaptable.ttfcmapsubtabledescription) | CMap alt tablosu hakkında kısa bilgi sağlar. |

### Ayrıca Bakınız

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


