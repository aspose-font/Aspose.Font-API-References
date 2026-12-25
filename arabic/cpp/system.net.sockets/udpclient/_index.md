---
title: "System::Net::Sockets::UdpClient فئة"
linktitle: "UdpClient"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Net::Sockets::UdpClient. توفر خدمات شبكة بروتوكول بيانات المستخدم (UDP). يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() . لا تقم بإنشاء مثال لهذا النوع على المكدس أو باستخدام العامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 700
url: /ar/cpp/system.net.sockets/udpclient/
---
## UdpClient class


توفر خدمات شبكة بروتوكول بيانات المستخدم (UDP). يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) . لا تقم بإنشاء مثال لهذا النوع على المكدس أو باستخدام العامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class UdpClient : public System::IDisposable
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Close](./close/)() | يغلق اتصال UDP. |
| [Connect](./connect/)(String, int32_t) | يقوم بإنشاء اتصال إلى المنفذ المحدد على المضيف المحدد. |
| [Connect](./connect/)(System::SharedPtr\<IPAddress\>, int32_t) | يقوم بإنشاء اتصال مع المضيف على العنوان المحدد على المنفذ المحدد. |
| [Connect](./connect/)(System::SharedPtr\<IPEndPoint\>) | يقوم بإنشاء اتصال بنقطة نهاية عن بُعد. |
| [Dispose](./dispose/)() override | يطلق الموارد المدارة وغير المدارة المستخدمة بواسطة [UdpClient](./). |
| [get_Client](./get_client/)() | معلومات RTTI. |
| [Receive](./receive/)(System::SharedPtr\<IPEndPoint\>\&) | يعيد حزمة بيانات أرسلتها الخادم. |
| [Send](./send/)(System::ArrayPtr\<uint8_t\>, int32_t, System::SharedPtr\<IPEndPoint\>) | يرسل حزمة UDP إلى المضيف عند نقطة النهاية البعيدة. |
| [Send](./send/)(System::ArrayPtr\<uint8_t\>, int32_t, String, int32_t) | يرسل حزمة UDP إلى المنفذ المحدد على المضيف البعيد المحدد. |
| [Send](./send/)(System::ArrayPtr\<uint8_t\>, int32_t) | يرسل حزمة UDP إلى مضيف بعيد. |
| [set_Client](./set_client/)(System::SharedPtr\<Socket\>) | يُستخدم لتوفير مقبس الشبكة الأساسي. |
| [UdpClient](./udpclient/)() | يُنشئ مثالًا جديدًا من الفئة [UdpClient](./). |
| [UdpClient](./udpclient/)(AddressFamily) | يُنشئ مثالًا جديدًا من الفئة [UdpClient](./). |
| [UdpClient](./udpclient/)(int32_t) | يُنشئ مثالًا جديدًا من الفئة [UdpClient](./). |
| [UdpClient](./udpclient/)(int32_t, AddressFamily) | يُنشئ مثالًا جديدًا من الفئة [UdpClient](./). |
| [UdpClient](./udpclient/)(System::SharedPtr\<IPEndPoint\>) | يُنشئ مثالًا جديدًا من الفئة [UdpClient](./). param local EP النقطة النهاية المحلية التي تربط بها اتصال UDP. |
| [UdpClient](./udpclient/)(String, int32_t) | ينشئ مثالًا جديدًا من الفئة [UdpClient](./) ويتصل بالمضيف البعيد المحدد على المنفذ المحدد. |
## انظر أيضًا

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Net::Sockets](../)
* Library [Aspose.Font for C++](../../)
