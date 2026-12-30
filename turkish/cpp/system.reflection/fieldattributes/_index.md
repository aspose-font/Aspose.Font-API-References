---
title: "System::Reflection::FieldAttributes enum"
linktitle: "FieldAttributes"
second_title: "Aspose.Font C++ için"
description: "System::Reflection::FieldAttributes enum. C++'ta yansıtılan alan öznitelikleri."
type: docs
weight: 1300
url: /tr/cpp/system.reflection/fieldattributes/
---
## FieldAttributes enum


Yansıtılan alan öznitelikleri.

```cpp
enum class FieldAttributes
```

### Values

| Name | Value | Açıklama |
| --- | --- | --- |
| FieldAccessMask | 7 | Üye erişim maskesi. Erişilebilirlik bilgilerini almak için bu maskeyi kullanın. |
| PrivateScope | 0 | Referans verilemeyen üyeler. |
| Private | 1 | Özel üyeler. |
| FamANDAssem | 2 | Özel ve derleme kapsamlı üyeler. |
| Derleme | 3 | Derleme kapsamlı üyeler. |
| Aile | 4 | Tip ve alt tipler tarafından erişilebilen üyeler. |
| FamORAssem | 5 | Tip, alt tipler ve derleme tarafından erişilebilen üyeler. |
| Genel | 6 | Herkes tarafından erişilebilen üyeler. |
| Statik | 16 | Örnek üyelere karşıt olarak statik üyeler. |
| InitOnly | 32 | Sadece başlatılabilen ancak değiştirilemeyen sabit üyeler. |
| Literal | 64 | Derleme zamanında sabit üyeler. |
| NotSerialized | 128 | Serileştirilmemiş üyeler. |
| SpecialName | 512 | Aşağıdaki adlardan birine ait özel alan. |
| PinvokeImpl | 8192 | Interop yönlendirilmiş uygulama. |
| ReservedMask | 38144 | Yalnızca çalışma zamanında kullanım için ayrılmış bayraklar. |
| RTSpecialName | 1024 | Runtime adı kodlamasını kontrol etmelidir. |
| HasFieldMarshal | 4096 | Marshalling bilgisi mevcuttur. |
| HasDefault | 32768 | Varsayılan değer mevcuttur. |
| HasFieldRVA | 256 | RVA mevcuttur. |

## Ayrıca Bakınız

* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
