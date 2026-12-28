---
title: "Type1MetricFont.Encoding"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Propiedad de Type1MetricFont. La codificación se define en el archivo de métricas. StandardAdobeEncoding la codificación se rellena automáticamente"
type: docs
weight: 10
url: /es/net/aspose.font.type1/type1metricfont/encoding/
---
## Type1MetricFont.Encoding property

La codificación se define en el archivo de métricas. StandardAdobeEncoding: la codificación se rellena automáticamente.

```csharp
public override IFontEncoding Encoding { get; }
```

## Ejemplos

Específico de fuente: el usuario debe proporcionar la codificación específica de la siguiente manera:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u\"space\", u\"a1\", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u\"ZapfDingbats\", zapfDingbatsEncoding);

### Ver también

* interface [IFontEncoding](../../../aspose.font/ifontencoding/)
* class [Type1MetricFont](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


