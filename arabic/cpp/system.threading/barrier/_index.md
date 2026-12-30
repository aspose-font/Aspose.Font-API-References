---
title: "System::Threading::Barrier فئة"
linktitle: "Barrier"
second_title: "Aspose.Font لـ C++"
description: "System::Threading::Barrier فئة. تمكّن عدة خيوط من المزامنة عند حد المرحلة. يجب إنشاء كائنات هذه الفئة باستخدام System::MakeObject() فقط في C++."
type: docs
weight: 200
url: /ar/cpp/system.threading/barrier/
---
## Barrier class


تمكّن عدة خيوط من المزامنة عند حد المرحلة. يجب إنشاء كائنات هذه الفئة باستخدام [System::MakeObject()](../../system/makeobject/).

```cpp
class Barrier : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | عدد المرحلة الحالية (يبدأ من 0؛ .NET يستخدم قيمة 64‑بت). |
| [get_ParticipantCount](./get_participantcount/)() const | عدد المشاركين المطلوب لكل مرحلة. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | المشاركون الذين لم يصلوا بعد إلى المرحلة الحالية. |
| [SignalAndWait](./signalandwait/)() | يشير إلى الوصول ويحجب حتى يصل جميع المشاركين. |
| [SignalAndWait](./signalandwait/)(int) | يشير إلى الوصول ويحجب حتى يصل الجميع أو ينقضي مهلة الانتظار. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
