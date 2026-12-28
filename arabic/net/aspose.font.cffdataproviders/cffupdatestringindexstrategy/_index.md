---
title: "تعداد CffUpdateStringIndexStrategy"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "Aspose.Font.CffDataProviders.CffUpdateStringIndexStrategy التعداد. يحدد كيفية إضافة السلاسل إلى تخزين CFF String INDEX. عندما نحاول إضافة سلسلة ما إلى CFF String INDEX قد يحدث أن تكون هذه السلسلة موجودة بالفعل في String INDEX. باستخدام الخيار SearchForDuplicates يمكننا فرض البحث عبر String INDEX لاكتشاف ما إذا كانت هذه السلسلة موجودة أم لا. هذا النهج يوفر مساحة في بنية String INDEX لكنه يتطلب وقتًا أكبر لإضافة السلسلة"
type: docs
weight: 70
url: /ar/net/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enumeration

يحدد كيفية إضافة السلاسل إلى تخزين CFF String INDEX. عندما نحاول إضافة سلسلة ما إلى CFF String INDEX، قد يحدث أن تكون هذه السلسلة موجودة بالفعل في String INDEX. باستخدام الخيار SearchForDuplicates يمكننا فرض البحث عبر String INDEX لاكتشاف ما إذا كانت هذه السلسلة موجودة أم لا. هذا النهج يوفر مساحة في بنية String INDEX، لكنه يتطلب وقتًا أكبر لإضافة السلسلة.

```csharp
public enum CffUpdateStringIndexStrategy
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| SearchForDuplicates | `0` | يحدد أن البحث عن السلسلة التي سيتم إضافتها يجب أن يتم في بنية String INDEX لتجنب إضافة المكررات. |
| AddStringAsIs | `1` | يحدد أنه لا يجب إجراء أي فحص للمكررات عند إضافة سلسلة. هذا النهج يعمل أسرع، لكنه قد يؤدي إلى استخدام غير فعال للذاكرة في String INDEX. |

### انظر أيضًا

* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


