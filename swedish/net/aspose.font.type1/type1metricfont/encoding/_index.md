---
title: "Type1MetricFont.Encoding"
second_title: "Aspose.Font för .NET API-referens"
description: "Type1MetricFont egenskap. Kodning definieras i metrics-filen. StandardAdobeEncoding kodningen fylls i automatiskt"
type: docs
weight: 10
url: /sv/net/aspose.font.type1/type1metricfont/encoding/
---
## Type1MetricFont.Encoding property

Kodning definieras i metrikfilen. StandardAdobeEncoding: kodningen fylls i automatiskt.

```csharp
public override IFontEncoding Encoding { get; }
```

## Exempel

FontSpecific: användaren bör ange den specifika kodningen på följande sätt:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Se även

* interface [IFontEncoding](../../../aspose.font/ifontencoding/)
* class [Type1MetricFont](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


