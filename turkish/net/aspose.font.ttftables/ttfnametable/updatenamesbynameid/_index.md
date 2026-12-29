---
title: "TtfNameTable.UpdateNamesByNameId"
second_title: "Aspose.Font for .NET API Referansı"
description: "TtfNameTable yöntemi. nameId parametresiyle belirtilen mantıksal dize kategorisiyle ilişkili tüm kayıtları seçer ve bu kayıtlardaki name alanı dize verisini günceller. platform, platformID, Platformspecific kodlama ID ve language Language ID ile ilgili alanlar bu yöntem tarafından etkilenmez. Yalnızca name dize verisi yeni bir adla değiştirilir. Bu yöntemi dikkatli kullanın çünkü nameId ile ilişkili tüm platform ve diller için orijinal adları değiştirecektir. Orijinal adların farklı değerleri olduğu durumlarda, değiştirme işlemi bu değerlerin tümünü tek bir yeni değerle değiştirdiği için çakışmalara yol açabilir. Ve bu yeni değer bazı platform ve dillerle mantıksal tutarsızlık gösterebilir. Bu yöntem, orijinal adın tüm platform ve diller için tek bir temsiline sahip olduğu durumlarda faydalıdır; örneğin ad dize verisi İngilizce olduğunda."
type: docs
weight: 100
url: /tr/net/aspose.font.ttftables/ttfnametable/updatenamesbynameid/
---
## TtfNameTable.UpdateNamesByNameId method

Parametre *nameId* ile belirtilen mantıksal dize kategorisiyle ilgili tüm kayıtları seçer ve bu kayıtlardaki name alanını (dize verisi) günceller. Platform (platformID, Platform-specific encoding ID) ve dil (Language ID) ile ilgili alanlar bu yöntem tarafından etkilenmez. Yalnızca name dize verisi yeni bir adla değiştirilir. Bu yöntemi dikkatli kullanın, çünkü *nameId* ile ilişkili tüm platform ve dillerdeki orijinal adları değiştirecektir. Orijinal adlar farklı değerlerde olduğunda, değiştirme işlemi bu değerlerin tümünü tek bir yeni değerle değiştirdiği için çakışmalara yol açabilir. Ve bu yeni değer bazı platform ve dillerle mantıksal tutarsızlık gösterebilir. Bu yöntem, orijinal adın tüm platform ve diller için tek bir temsiline sahip olduğu durumlarda faydalıdır; örneğin, ad dize verisi İngilizce olduğunda.

```csharp
public void UpdateNamesByNameId(NameId nameId, string newName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | NameId | İsim tanımlayıcısı, mantıksal dize kategorisi, [`NameId`](../../ttfnametable.nameid/) enumarasyonu ile belirtilir |
| newName | Dize | Yeni ad veya yeni dize verisi |

### Ayrıca Bakınız

* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


