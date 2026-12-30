---
title: "TtfNameTable"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF Yazı Tipi dosyasının ad tablosunu temsil eder."
type: docs
weight: 114
url: /tr/java/com.aspose.font/ttfnametable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfNameTable extends TtfTableBase
```

TTF Yazı Tipi dosyasının "name" tablosunu temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [addMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, int platformSpecificId, NameId nameId)](#addMultiLanguageNames-com.aspose.font.MultiLanguageString-com.aspose.font.PlatformId-int-com.aspose.font.NameId-) | Geçilen  mlNames  nesnesinden tüm çok dilli dizeleri çıkarır ve geçilen  platformId ,  platformSpecificId  ve  nameId  parametrelerini kullanarak çıkarılan her dize için karşılık gelen NameRecord yapısını oluşturur. |
| [addName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, String name)](#addName-com.aspose.font.NameId-com.aspose.font.PlatformId-int-int-java.lang.String-) | Tabloya bir giriş ekler. |
| [deleteRecords(PlatformId platformId, int platformSpecificId)](#deleteRecords-com.aspose.font.PlatformId-int-) | Belirtilen platformla ilgili tüm kayıtları siler. |
| [deleteRecords(PlatformId platformId, int platformSpecificId, NameId nameId)](#deleteRecords-com.aspose.font.PlatformId-int-com.aspose.font.NameId-) | Geçilen parametrelerle ilgili tüm kayıtları siler. |
| [deleteRecords(PlatformId platformId, int platformSpecificId, NameId nameId, int languageId)](#deleteRecords-com.aspose.font.PlatformId-int-com.aspose.font.NameId-int-) | Belirtilen parametrelerle ilgili kayıt(ları) siler. |
| [deleteRecordsByNameId(NameId nameId)](#deleteRecordsByNameId-com.aspose.font.NameId-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllNameRecords()](#getAllNameRecords--) | Tablodan tüm NameRecord yapılarını döndürür. |
| [getClass()](#getClass--) |  |
| [getMultiLanguageNameById(NameId nameId)](#getMultiLanguageNameById-com.aspose.font.NameId-) | nameId ile bir adı döndürür. |
| [getMultiLanguageNameById(NameId nameId, PlatformId platformId)](#getMultiLanguageNameById-com.aspose.font.NameId-com.aspose.font.PlatformId-) | Geçilen platform tanımlayıcısını kullanarak nameId ile bir adı döndürür. |
| [getMultiLanguageNameById(NameId nameId, PlatformId platformId, int platformSpecificId)](#getMultiLanguageNameById-com.aspose.font.NameId-com.aspose.font.PlatformId-int-) | MultiLanguageString türünde bir nesne olarak bir adı döndürür. |
| [getNameById(NameId nameId)](#getNameById-com.aspose.font.NameId-) | nameId bulunursa bir adı döndürür, aksi takdirde null döndürür. |
| [getNameRecordsByNameId(NameId nameId)](#getNameRecordsByNameId-com.aspose.font.NameId-) | NameId alanı geçilen nameId değerine eşit olan tüm NameRecord yapılarını döndürür. |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [updateName(PlatformId platformId, int platformSpecificId, NameId nameId, int languageId, String newName)](#updateName-com.aspose.font.PlatformId-int-com.aspose.font.NameId-int-java.lang.String-) | Belirtilen platforma (platformId ve platformSpecificId kombinasyonu), kategoriye (nameId) ve dile (languageId) ilişkin kayıt(larda) adı günceller. |
| [updateNamesByNameId(NameId nameId, String newName)](#updateNamesByNameId-com.aspose.font.NameId-java.lang.String-) | Parametre nameId ile belirtilen mantıksal dize kategorisiyle ilgili tüm kayıtları seçer ve bu kayıtlardaki name alanını (dize verisi) günceller. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### addMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, int platformSpecificId, NameId nameId) {#addMultiLanguageNames-com.aspose.font.MultiLanguageString-com.aspose.font.PlatformId-int-com.aspose.font.NameId-}
```
public void addMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, int platformSpecificId, NameId nameId)
```


Geçilen  mlNames  nesnesinden tüm çok dilli dizeleri çıkarır ve geçilen  platformId ,  platformSpecificId  ve  nameId  parametrelerini kullanarak çıkarılan her dize için karşılık gelen NameRecord yapısını oluşturur. languageID alanının değeri mlNames nesnesinden çıkarılır. Yeni oluşturulan kayıt tabloya eklenir. Eğer platformID, platformSpecificID, nameID ve, langugeId alanlarıyla yeni oluşturulan kayıt aynı ise, yeni oluşturulan kayıt eklenmez ve yalnızca dize verisi mevcut kayıt için güncellenir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| mlNames | [MultiLanguageString](../../com.aspose.font/multilanguagestring) | Çok dilli dize |
| platformId | [PlatformId](../../com.aspose.font/platformid) | Platform tanımlayıcısı |
| platformSpecificId | int | Platforma özgü kodlama tanımlayıcısı |
| nameId | [NameId](../../com.aspose.font/nameid) | NameId sayımıyla belirtilen ad tanımlayıcısı, mantıksal dize kategorisi |

### addName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, String name) {#addName-com.aspose.font.NameId-com.aspose.font.PlatformId-int-int-java.lang.String-}
```
public void addName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, String name)
```


Tabloya bir giriş ekler. Eklenmek istenen dize veri kategorisi name parametresiyle belirtilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | [NameId](../../com.aspose.font/nameid) | Ad tanımlayıcısı, mantıksal dize kategorisi, [NameId](../../com.aspose.font/nameid) sayımıyla belirtilen. |
| platformId | [PlatformId](../../com.aspose.font/platformid) | Platform tanımlayıcısı. |
| platformSpecificId | int | Platforma özgü kodlama tanımlayıcısı. Lütfen, şu sayımlardan birinin değerini kullanın - UnicodePlatformSpecificId, MacPlatformSpecificId, MSPlatformSpecificId. Hangi sayımın kullanılacağı bağlam (platformId parametresi) tarafından belirlenir. |
| languageId | int | Dil tanımlayıcısı. Lütfen, bağlama bağlı olarak (platformId parametresiyle tanımlanan) MSLanguageId veya MacLanguageId sayımlarından birinin değerini kullanın. |
| ad | java.lang.String | Gerçek dize verisi. |

### deleteRecords(PlatformId platformId, int platformSpecificId) {#deleteRecords-com.aspose.font.PlatformId-int-}
```
public void deleteRecords(PlatformId platformId, int platformSpecificId)
```


Belirtilen platformla ilgili tüm kayıtları siler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| platformId | [PlatformId](../../com.aspose.font/platformid) | Platform tanımlayıcısı |
| platformSpecificId | int | Platforma özgü kodlama tanımlayıcısı |

### deleteRecords(PlatformId platformId, int platformSpecificId, NameId nameId) {#deleteRecords-com.aspose.font.PlatformId-int-com.aspose.font.NameId-}
```
public void deleteRecords(PlatformId platformId, int platformSpecificId, NameId nameId)
```


Geçilen parametrelerle ilgili tüm kayıtları siler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| platformId | [PlatformId](../../com.aspose.font/platformid) | Platform tanımlayıcısı |
| platformSpecificId | int | Platforma özgü kodlama tanımlayıcısı |
| nameId | [NameId](../../com.aspose.font/nameid) | NameId sayımıyla belirtilen ad tanımlayıcısı, mantıksal dize kategorisi |

### deleteRecords(PlatformId platformId, int platformSpecificId, NameId nameId, int languageId) {#deleteRecords-com.aspose.font.PlatformId-int-com.aspose.font.NameId-int-}
```
public void deleteRecords(PlatformId platformId, int platformSpecificId, NameId nameId, int languageId)
```


Belirtilen parametrelerle ilgili kayıt(ları) siler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| platformId | [PlatformId](../../com.aspose.font/platformid) | Platform tanımlayıcısı |
| platformSpecificId | int | Platforma özgü kodlama tanımlayıcısı |
| nameId | [NameId](../../com.aspose.font/nameid) | NameId sayımıyla belirtilen ad tanımlayıcısı, mantıksal dize kategorisi |
| languageId | int | Dil tanımlayıcısı |

### deleteRecordsByNameId(NameId nameId) {#deleteRecordsByNameId-com.aspose.font.NameId-}
```
public void deleteRecordsByNameId(NameId nameId)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | [NameId](../../com.aspose.font/nameid) |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAllNameRecords() {#getAllNameRecords--}
```
public NameRecord[] getAllNameRecords()
```


Tablodan tüm NameRecord yapılarını döndürür.

**Returns:**
com.aspose.font.NameRecord[] - Tablo'dan tüm NameRecord yapıları.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getMultiLanguageNameById(NameId nameId) {#getMultiLanguageNameById-com.aspose.font.NameId-}
```
public MultiLanguageString getMultiLanguageNameById(NameId nameId)
```


nameId ile bir adı döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | [NameId](../../com.aspose.font/nameid) | ad Id. |

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - name
### getMultiLanguageNameById(NameId nameId, PlatformId platformId) {#getMultiLanguageNameById-com.aspose.font.NameId-com.aspose.font.PlatformId-}
```
public MultiLanguageString getMultiLanguageNameById(NameId nameId, PlatformId platformId)
```


Geçilen platform tanımlayıcısını kullanarak nameId ile bir adı döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | [NameId](../../com.aspose.font/nameid) | Ad Id. |
| platformId | [PlatformId](../../com.aspose.font/platformid) | Platform Kimliği. |

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Name.
### getMultiLanguageNameById(NameId nameId, PlatformId platformId, int platformSpecificId) {#getMultiLanguageNameById-com.aspose.font.NameId-com.aspose.font.PlatformId-int-}
```
public MultiLanguageString getMultiLanguageNameById(NameId nameId, PlatformId platformId, int platformSpecificId)
```


MultiLanguageString türünde bir nesne olarak bir ad döndürür. Metod, geçirilen nameId, platformId ve platformSpecificId parametreleriyle eşleşen tüm NameRecord yapılarını toplar ve ardından bu yapıların listesine dayanarak sonuç nesnesini oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | [NameId](../../com.aspose.font/nameid) | Ad Id. |
| platformId | [PlatformId](../../com.aspose.font/platformid) | Platform Kimliği. |
| platformSpecificId | int | Platforma özgü Id. |

**Returns:**
[MultiLanguageString](../../com.aspose.font/multilanguagestring) - Name.
### getNameById(NameId nameId) {#getNameById-com.aspose.font.NameId-}
```
public String getNameById(NameId nameId)
```


nameId bulunursa bir adı döndürür, aksi takdirde null döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | [NameId](../../com.aspose.font/nameid) | ad tanımlayıcısı |

**Returns:**
java.lang.String - ad
### getNameRecordsByNameId(NameId nameId) {#getNameRecordsByNameId-com.aspose.font.NameId-}
```
public NameRecord[] getNameRecordsByNameId(NameId nameId)
```


NameId alanı verilen nameId değerine eşit olan tüm NameRecord yapılarını döndürür. Kayıt bulunamazsa, boş bir dizi döndürülür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | [NameId](../../com.aspose.font/nameid) | ad tanımlayıcısı |

**Returns:**
com.aspose.font.NameRecord[] - NameRecord yapıların dizisi
### getOffset() {#getOffset--}
```
public long getOffset()
```


sfnt'nin başlangıcından ofseti alır.

**Returns:**
long - sfnt'nin başlangıcından ofset.
### getTag() {#getTag--}
```
public static String getTag()
```


Tablo etiketini alır.

**Returns:**
java.lang.String - Tablo etiketi.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


TTF tablo deposuna referans.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### updateName(PlatformId platformId, int platformSpecificId, NameId nameId, int languageId, String newName) {#updateName-com.aspose.font.PlatformId-int-com.aspose.font.NameId-int-java.lang.String-}
```
public void updateName(PlatformId platformId, int platformSpecificId, NameId nameId, int languageId, String newName)
```


Belirtilen platforma (platformId ve platformSpecificId kombinasyonu), kategoriye (nameId) ve dile (languageId) ilişkin kayıt(larda) adı günceller.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| platformId | [PlatformId](../../com.aspose.font/platformid) | Platform tanımlayıcısı |
| platformSpecificId | int | Platforma özgü kodlama tanımlayıcısı |
| nameId | [NameId](../../com.aspose.font/nameid) | NameId sayımıyla belirtilen ad tanımlayıcısı, mantıksal dize kategorisi |
| languageId | int | Dil tanımlayıcısı |
| newName | java.lang.String | Yeni ad veya yeni dize verisi |

### updateNamesByNameId(NameId nameId, String newName) {#updateNamesByNameId-com.aspose.font.NameId-java.lang.String-}
```
public void updateNamesByNameId(NameId nameId, String newName)
```


Parametre nameId ile belirtilen mantıksal dize kategorisiyle ilişkili tüm kayıtları seçer ve bu kayıtlardaki ad alanını (dize verisi) günceller. Platform (platformID, Platform-specific encoding ID) ve dil (Language ID) ile ilgili alanlar bu yöntem tarafından etkilenmez. Sadece ad dize verisi yeni bir adla değiştirilir. Bu yöntemi dikkatli kullanın, çünkü nameId ile ilişkili tüm platformlar ve diller için orijinal adları değiştirecektir. Orijinal adlar farklı değerlerde olduğunda çakışmalara yol açabilir, çünkü değiştirme işlemi bu değerlerin tümünü tek bir yeni değerle değiştirir. Ve bu yeni değer bazı platformlar ve dillerle mantıksal bir tutarsızlık gösterebilir. Bu yöntem, orijinal adın tüm platformlar ve diller için tek bir temsiline sahip olduğu durumlarda faydalıdır; örneğin, ad dize verisi İngilizce dilinde olduğunda.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | [NameId](../../com.aspose.font/nameid) | NameId sayımıyla belirtilen ad tanımlayıcısı, mantıksal dize kategorisi |
| newName | java.lang.String | Yeni ad veya yeni dize verisi |

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

