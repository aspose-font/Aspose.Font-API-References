---
title: "Type1MetricFont.Encoding"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Proprietà di Type1MetricFont. La codifica è definita nel file di metriche. StandardAdobeEncoding la codifica viene popolata automaticamente"
type: docs
weight: 10
url: /it/net/aspose.font.type1/type1metricfont/encoding/
---
## Type1MetricFont.Encoding property

La codifica è definita nel file di metriche. StandardAdobeEncoding: la codifica viene popolata automaticamente.

```csharp
public override IFontEncoding Encoding { get; }
```

## Esempi

FontSpecific: l'utente dovrebbe fornire la codifica specifica nel seguente modo:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Vedi anche

* interface [IFontEncoding](../../../aspose.font/ifontencoding/)
* class [Type1MetricFont](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


