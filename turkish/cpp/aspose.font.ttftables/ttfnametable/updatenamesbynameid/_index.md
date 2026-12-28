---
title: "Aspose::Font::TtfTables::TtfNameTable::UpdateNamesByNameId metodu"
linktitle: "UpdateNamesByNameId"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::TtfTables::TtfNameTable::UpdateNamesByNameId metodu. nameId parametresiyle belirtilen mantıksal dize kategorisiyle ilgili tüm kayıtları seçer ve bu kayıtlardaki name alanını (string data) günceller. Platform (platformID, Platform-specific encoding ID) ve dil (Language ID) ile ilgili alanlar bu yöntem tarafından etkilenmez. Yalnızca name dize verisi yeni bir adla değiştirilir. Bu yöntemi dikkatli kullanın, çünkü nameId ile ilişkili tüm platform ve diller için orijinal adları değiştirecektir. Orijinal adlar farklı değerler içeriyorsa, değiştirme işlemi bu değerlerin tümünü tek bir yeni değerle değiştirdiği için çakışmalara yol açabilir. Ayrıca bu yeni değer bazı platform ve dillerle mantıksal tutarsızlık gösterebilir. Bu yöntem, orijinal adın tüm platform ve diller için tek bir temsile sahip olduğu durumlarda faydalıdır; örneğin, ad dize verisi C++'ta İngilizce olduğunda."
type: docs
weight: 1100
url: /tr/cpp/aspose.font.ttftables/ttfnametable/updatenamesbynameid/
---
## TtfNameTable::UpdateNamesByNameId method


Parametre nameId ile belirtilen mantıksal dize kategorisiyle ilgili tüm kayıtları seçer ve bu kayıtlardaki name alanını (dize verisi) günceller. Platform (platformID, Platform-specific encoding ID) ve dil (Language ID) ile ilgili alanlar bu yöntem tarafından etkilenmez. Yalnızca ad dize verisi yeni bir adla değiştirilir. Bu yöntemi dikkatli kullanın; çünkü nameId ile ilişkili tüm platform ve dillerdeki orijinal adları değiştirir. Orijinal adların farklı değerleri olduğu durumlarda çakışmalara yol açabilir, çünkü değiştirme işlemi bu değerlerin tümünü tek bir yeni değerle değiştirir. Ve bu yeni değer bazı platform ve dillerle mantıksal tutarsızlık gösterebilir. Bu yöntem, orijinal adın tüm platform ve diller için tek bir temsiline sahip olduğu durumlarda faydalıdır; örneğin, ad dize verisi İngilizce olduğunda.

```cpp
void Aspose::Font::TtfTables::TtfNameTable::UpdateNamesByNameId(TtfNameTable::NameId nameId, const System::String &newName)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | TtfNameTable::NameId | Ad tanımlayıcısı, mantıksal dize kategorisi, [NameId](../nameid/) sayımıyla belirtilir |
| newName | const System::String\& | Yeni ad veya yeni dize verisi |

## Ayrıca Bakınız

* Enum [NameId](../nameid/)
* Class [String](../../../system/string/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
