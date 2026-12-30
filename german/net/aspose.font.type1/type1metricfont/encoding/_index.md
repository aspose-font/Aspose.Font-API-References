---
title: "Type1MetricFont.Encoding"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Type1MetricFont-Eigenschaft. Die Kodierung ist in der Metrikdatei definiert. Bei StandardAdobeEncoding wird die Kodierung automatisch befüllt"
type: docs
weight: 10
url: /de/net/aspose.font.type1/type1metricfont/encoding/
---
## Type1MetricFont.Encoding property

Kodierung ist in der Metrikdatei definiert. StandardAdobeEncoding: Die Kodierung wird automatisch befüllt.

```csharp
public override IFontEncoding Encoding { get; }
```

## Beispiele

Fontspezifisch: Der Benutzer sollte die spezifische Kodierung wie folgt bereitstellen:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Siehe auch

* interface [IFontEncoding](../../../aspose.font/ifontencoding/)
* class [Type1MetricFont](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


