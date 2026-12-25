---
title: "System::Net::Sockets::UdpClient::Receive method"
linktitle: "يعطل المقبس للاستقبال."
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Net::Sockets::UdpClient::Receive. تُرجع حزمة بيانات أُرسلت من قبل خادم في C++."
type: docs
weight: 600
url: /ar/cpp/system.net.sockets/udpclient/receive/
---
## UdpClient::Receive method


يعيد حزمة بيانات أرسلتها الخادم.

```cpp
System::ArrayPtr<uint8_t> System::Net::Sockets::UdpClient::Receive(System::SharedPtr<IPEndPoint> &remoteEP)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| remoteEP | System::SharedPtr\<IPEndPoint\>\& | نقطة النهاية [IPEndPoint](../../../system.net/ipendpoint/) التي تمثل المضيف البعيد الذي أُرسلت منه البيانات. |

### ReturnValue

مصفوفة بايت سيتم تعيين البيانات المستلمة فيها.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPEndPoint](../../../system.net/ipendpoint/)
* Class [UdpClient](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
