---
title: "System::OperatingSystem فئة"
linktitle: "OperatingSystem"
second_title: "Aspose.Font لـ C++"
description: "System::OperatingSystem فئة. تمثل نظام تشغيل معين وتوفر معلومات عنه. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 5700
url: /ar/cpp/system/operatingsystem/
---
## OperatingSystem class


تمثل نظام تشغيل معين وتوفر معلومات عنه. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم أبدًا بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class OperatingSystem
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Platform](./get_platform/)() const | يرجع معرف المنصة لنظام التشغيل الممثل بواسطة الكائن الحالي. |
| [get_ServicePack](./get_servicepack/)() const | يرجع اسم حزمة الخدمة لنظام التشغيل الممثل بواسطة الكائن الحالي. |
| [get_Version](./get_version/)() const | يرجع إشارة ثابتة إلى كائن [Version](../version/) يمثل إصدار نظام التشغيل الممثل بواسطة الكائن الحالي. |
| [get_VersionString](./get_versionstring/)() const | يرجع تمثيل السلسلة النصية لإصدار نظام التشغيل الممثل بواسطة الكائن الحالي. |
| static [IsFreeBSD](./isfreebsd/)() | يشير إلى ما إذا كان التطبيق الحالي يعمل على FreeBSD. |
| static [IsLinux](./islinux/)() | يشير إلى ما إذا كان التطبيق الحالي يعمل على Linux. |
| static [IsMacOS](./ismacos/)() | يشير إلى ما إذا كان التطبيق الحالي يعمل على MacOS. |
| static [IsOSPlatform](./isosplatform/)(const String\&) | يشير إلى ما إذا كان التطبيق الحالي يعمل على المنصة المحددة. |
| static [IsWindows](./iswindows/)() | يشير إلى ما إذا كان التطبيق الحالي يعمل على [Windows](../../system.windows/). |
| [OperatingSystem](./operatingsystem/)(PlatformID, const Version\&) | ينشئ مثيلًا يمثل نظام تشغيل محدد بمعرف منصة وإصدار معين. |
| [OperatingSystem](./operatingsystem/)(PlatformID, const Version\&, const String\&) | ينشئ مثيلاً يمثل نظام تشغيل محدد بمعرف منصة معين، وإصدار، وحزمة خدمات. |
| [ToString](./tostring/)() const | يرجع تمثيل السلسلة النصية لإصدار نظام التشغيل الممثل بواسطة الكائن الحالي. |
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
