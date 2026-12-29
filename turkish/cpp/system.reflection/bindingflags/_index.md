---
title: "System::Reflection::BindingFlags enum"
linktitle: "BindingFlags"
second_title: "Aspose.Font C++ için"
description: "System::Reflection::BindingFlags enum. C++'da üye ve tip arama modlarını ve bağlamaları tanımlar."
type: docs
weight: 1200
url: /tr/cpp/system.reflection/bindingflags/
---
## BindingFlags enum


Üyeleri ve türleri arama modlarını ve bağlamaları tanımlar.

```cpp
enum class BindingFlags
```

### Values

| Name | Value | Açıklama |
| --- | --- | --- |
| Varsayılan | 0 | Özel seçenek yok. |
| IgnoreCase | 1 | Öğe aranırken adın büyük/küçük harf duyarlılığını yoksayar. |
| DeclaredOnly | 2 | Yalnızca tipte bildirilen üyeleri ve temel tiplerde bulunmayanları ara. |
| Örnek | 4 | Örnek üyeleri gözden geçirin. |
| Statik | 8 | Statik üyeleri gözden geçirin. |
| Genel | 16 | Genel üyeleri gözden geçirin. |
| GenelOlmayan | 32 | Genel olmayan üyeleri gözden geçirin. |
| DüzleştirilmişHiyerarşi | 64 | Temel tipin genel ve korumalı statik üyelerini gözden geçirin. |
| YöntemiÇağır | 256 | Yöntemi çağırır. |
| ÖrnekOluştur | 512 | Yansıtılan tip örneğini oluşturur. |
| AlanAl | 1024 | Alan değerini alır. |
| AlanAyarla | 2048 | Alan değerini ayarlar. |
| ÖzellikAl | 4096 | Özellik değerini alır. |
| ÖzellikAyarla | 8192 | Özellik değerini ayarlar. |
| DispÖzellikKoy | 16384 | COM özelliğini koyar. |
| RefDispÖzellikKoy | 32768 | COM referans özelliğini koyar. |
| TamBağlama | 65536 | Tür bağlamı kesin olmalı, herhangi bir tür değişikliği olmamalıdır. |
| SuppressChangeType | 131072 | Desteklenmiyor. |
| OptionalParamBinding | 262144 | Argüman sayısına göre aşırı yüklemeyi seçer. |
| IgnoreReturn | 16777216 | COM etkileşim dönüş değerini yok sayar. |

## Ayrıca Bakınız

* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
