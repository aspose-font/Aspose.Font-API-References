---
title: "System::OperatingSystem class"
linktitle: "OperatingSystem"
second_title: "Aspose.Font C++ için"
description: "System::OperatingSystem sınıfı. Belirli bir işletim sistemini temsil eder ve onun hakkında bilgi sağlar. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak tahsis edilmelidir. Bu tür bir örneği yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 5700
url: /tr/cpp/system/operatingsystem/
---
## OperatingSystem class


Belirli bir işletim sistemini temsil eder ve onun hakkında bilgi sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örneği yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class OperatingSystem
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Platform](./get_platform/)() const | Geçerli nesne tarafından temsil edilen işletim sisteminin platform tanımlayıcısını döndürür. |
| [get_ServicePack](./get_servicepack/)() const | Geçerli nesne tarafından temsil edilen işletim sisteminin servis paketi adını döndürür. |
| [get_Version](./get_version/)() const | Geçerli nesne tarafından temsil edilen işletim sisteminin sürümünü temsil eden bir [Version](../version/) nesnesine sabit referans döndürür. |
| [get_VersionString](./get_versionstring/)() const | Geçerli nesne tarafından temsil edilen işletim sisteminin sürümünün dize temsili döndürür. |
| static [IsFreeBSD](./isfreebsd/)() | Geçerli uygulamanın FreeBSD üzerinde çalışıp çalışmadığını gösterir. |
| static [IsLinux](./islinux/)() | Geçerli uygulamanın Linux üzerinde çalışıp çalışmadığını gösterir. |
| static [IsMacOS](./ismacos/)() | Geçerli uygulamanın MacOS üzerinde çalışıp çalışmadığını gösterir. |
| static [IsOSPlatform](./isosplatform/)(const String\&) | Geçerli uygulamanın belirtilen platformda çalışıp çalışmadığını gösterir. |
| static [IsWindows](./iswindows/)() | Geçerli uygulamanın [Windows](../../system.windows/) üzerinde çalışıp çalışmadığını gösterir. |
| [OperatingSystem](./operatingsystem/)(PlatformID, const Version\&) | Belirli bir platform kimliği ve sürüm olarak belirtilen bir işletim sistemini temsil eden bir örnek oluşturur. |
| [OperatingSystem](./operatingsystem/)(PlatformID, const Version\&, const String\&) | Belirli bir platform kimliği, sürüm ve servis paketi olarak belirtilen bir işletim sistemini temsil eden bir örnek oluşturur. |
| [ToString](./tostring/)() const | Geçerli nesne tarafından temsil edilen işletim sisteminin sürümünün dize temsili döndürür. |
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
