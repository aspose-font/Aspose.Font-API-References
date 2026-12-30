---
title: "Type1MetricFont.Encoding"
second_title: "Справочник API Aspose.Font для .NET"
description: "Свойство Type1MetricFont. Кодировка определяется в файле метрик. StandardAdobeEncoding кодировка заполняется автоматически"
type: docs
weight: 10
url: /ru/net/aspose.font.type1/type1metricfont/encoding/
---
## Type1MetricFont.Encoding property

Кодировка определяется в файле метрик. StandardAdobeEncoding: кодировка заполняется автоматически.

```csharp
public override IFontEncoding Encoding { get; }
```

## Примеры

FontSpecific: пользователь должен предоставить конкретную кодировку следующим образом:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u\"space\", u\"a1\", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u\"ZapfDingbats\", zapfDingbatsEncoding);

### См. также

* interface [IFontEncoding](../../../aspose.font/ifontencoding/)
* class [Type1MetricFont](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


