---
title: "Type1MetricFont.Encoding"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Propriété Type1MetricFont. L'encodage est défini dans le fichier de métriques. StandardAdobeEncoding, l'encodage est rempli automatiquement"
type: docs
weight: 10
url: /fr/net/aspose.font.type1/type1metricfont/encoding/
---
## Type1MetricFont.Encoding property

L'encodage est défini dans le fichier de métriques. StandardAdobeEncoding: l'encodage est rempli automatiquement.

```csharp
public override IFontEncoding Encoding { get; }
```

## Exemples

FontSpecific : l'utilisateur doit fournir l'encodage spécifique de la manière suivante :

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Voir aussi

* interface [IFontEncoding](../../../aspose.font/ifontencoding/)
* class [Type1MetricFont](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


