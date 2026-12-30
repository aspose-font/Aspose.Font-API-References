---
title: "Type1MetricFont.Encoding"
second_title: "Aspose.Font for .NET API Referansı"
description: "Type1MetricFont özelliği. Kodlama, metrik dosyasında tanımlanır. StandardAdobeEncoding kodlaması otomatik olarak doldurulur"
type: docs
weight: 10
url: /tr/net/aspose.font.type1/type1metricfont/encoding/
---
## Type1MetricFont.Encoding property

Kodlama metrik dosyasında tanımlanır. StandardAdobeEncoding: kodlama otomatik olarak doldurulur.

```csharp
public override IFontEncoding Encoding { get; }
```

## Örnekler

FontSpecific: kullanıcı aşağıdaki şekilde belirli kodlamayı sağlamalıdır:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Ayrıca Bakınız

* interface [IFontEncoding](../../../aspose.font/ifontencoding/)
* class [Type1MetricFont](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


