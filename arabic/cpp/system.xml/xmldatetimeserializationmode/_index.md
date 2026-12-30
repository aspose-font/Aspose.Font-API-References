---
title: "System::Xml::XmlDateTimeSerializationMode enum"
linktitle: "XmlDateTimeSerializationMode"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlDateTimeSerializationMode enum. يحدد كيفية معالجة قيمة الوقت عند التحويل بين النص و DateTime في C++."
type: docs
weight: 5800
url: /ar/cpp/system.xml/xmldatetimeserializationmode/
---
## XmlDateTimeSerializationMode enum


يحدد كيفية معالجة قيمة الوقت عند التحويل بين النص و [DateTime](../../system/datetime/).

```cpp
enum class XmlDateTimeSerializationMode
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| Local | 0 | عامل كوقت محلي. إذا كان كائن [DateTime](../../system/datetime/) يمثل توقيت عالمي منسق (UTC)، يتم تحويله إلى الوقت المحلي. |
| Utc | 1 | عامل كـ UTC. إذا كان كائن [DateTime](../../system/datetime/) يمثل وقتًا محليًا، يتم تحويله إلى UTC. |
| Unspecified | 2 | عامل كوقت محلي إذا كان يتم تحويل [DateTime](../../system/datetime/) إلى نص. إذا تم تحويل نص إلى [DateTime](../../system/datetime/)، فحوّل إلى وقت محلي إذا تم تحديد منطقة زمنية. |
| RoundtripKind | 3 | يجب الحفاظ على معلومات المنطقة الزمنية عند التحويل. |

## انظر أيضًا

* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
