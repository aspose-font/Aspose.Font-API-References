---
title: "MultiLanguageString"
second_title: "Aspose.Font Java için API Referansı"
description: "Çok dilli dizeyi temsil eder."
type: docs
weight: 69
url: /tr/java/com.aspose.font/multilanguagestring/
---
**Inheritance:**
java.lang.Object
```
public class MultiLanguageString
```

Çok dilli dizeyi temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [MultiLanguageString()](#MultiLanguageString--) | Boş MultiLanguageString oluşturur. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [addLanguageString(String str, int languageId)](#addLanguageString-java.lang.String-int-) | Belirli bir dilin dizesini ekler. |
| [containsString(String str)](#containsString-java.lang.String-) | Tüm dil dizileri içinde dize mevcutsa true döndürür. |
| [equals(Object objToCompare)](#equals-java.lang.Object-) | Nesneler eşit kabul edilirse true döndürür. |
| [getAllLanguageIds()](#getAllLanguageIds--) | Tüm dizeler için dil tanımlayıcılarını alır veya dize yoksa boş dizi döndürür. |
| [getAllStrings()](#getAllStrings--) | Tüm dillerin tüm dizelerini döndürür. |
| [getClass()](#getClass--) |  |
| [getEnglishString()](#getEnglishString--) | Bulunursa İngilizce dizeyi döndürür. |
| [getStringForLanguageId(int languageId)](#getStringForLanguageId-int-) | Geçilen dil tanımlayıcısına ilişkin dizeyi, bulunursa döndürür. |
| [hashCode()](#hashCode--) | GetHashCode uygulaması. |
| [isEmpty()](#isEmpty--) | MultiLanguageString'in dil dizeleri yoksa true. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(MultiLanguageString obj1, String obj2)](#op-Equality-com.aspose.font.MultiLanguageString-java.lang.String-) | Eşitlik operatörü uygulaması. |
| [op_Equality(String obj1, MultiLanguageString obj2)](#op-Equality-java.lang.String-com.aspose.font.MultiLanguageString-) | Eşitlik operatörü uygulaması. |
| [op_Inequality(MultiLanguageString obj1, String obj2)](#op-Inequality-com.aspose.font.MultiLanguageString-java.lang.String-) | Eşitsizlik operatörü uygulaması. |
| [op_Inequality(String obj1, MultiLanguageString obj2)](#op-Inequality-java.lang.String-com.aspose.font.MultiLanguageString-) | Eşitsizlik operatörü uygulaması. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MultiLanguageString() {#MultiLanguageString--}
```
public MultiLanguageString()
```


Boş MultiLanguageString oluşturur.

### addLanguageString(String str, int languageId) {#addLanguageString-java.lang.String-int-}
```
public void addLanguageString(String str, int languageId)
```


Belirli bir dilin dizesini ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| str | java.lang.String | Eklenecek dize. |
| languageId | int | Dil tanımlayıcısı |

### containsString(String str) {#containsString-java.lang.String-}
```
public boolean containsString(String str)
```


Tüm dil dizileri içinde dize mevcutsa true döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| str | java.lang.String | Kontrol edilecek dize. |

**Returns:**
boolean - Dize tüm dil dizelerinde mevcutsa True.
### equals(Object objToCompare) {#equals-java.lang.Object-}
```
public boolean equals(Object objToCompare)
```


Nesneler eşit kabul edilirse true döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| objToCompare | java.lang.Object | karşılaştırılacak nesne |

**Returns:**
boolean - karşılaştırma sonucu
### getAllLanguageIds() {#getAllLanguageIds--}
```
public int[] getAllLanguageIds()
```


Tüm dizeler için dil tanımlayıcılarını alır veya dize yoksa boş dizi döndürür.

**Returns:**
int[] - Dil tanımlayıcıları içeren dizi veya dize yoksa boş dizi.
### getAllStrings() {#getAllStrings--}
```
public String[] getAllStrings()
```


Tüm dillerin tüm dizelerini döndürür.

**Returns:**
java.lang.String[] - Tüm dillerin tüm dizelerinin dizisi.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getEnglishString() {#getEnglishString--}
```
public String getEnglishString()
```


Bulunursa İngilizce dize döndürür. Aksi takdirde ilk İngilizce olmayan dizeyi döndürür.

**Returns:**
java.lang.String - Bulunursa İngilizce dize, aksi takdirde ilk İngilizce olmayan dize.
### getStringForLanguageId(int languageId) {#getStringForLanguageId-int-}
```
public String getStringForLanguageId(int languageId)
```


Geçilen dil tanımlayıcısına ilişkin dizeyi bulursa döndürür. Aksi takdirde boş dize.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| languageId | int | Dil tanımlayıcısı. |

**Returns:**
java.lang.String - Geçilen dil tanımlayıcısına ilişkin dizeyi bulursa döndürür. Aksi takdirde boş dize.
### hashCode() {#hashCode--}
```
public int hashCode()
```


GetHashCode uygulaması.

**Returns:**
int - nesnenin karma kodu
### isEmpty() {#isEmpty--}
```
public boolean isEmpty()
```


MultiLanguageString'in dil dizeleri yoksa true.

**Returns:**
boolean - MultiLanguageString'in dillerin dizeleri yoksa True.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(MultiLanguageString obj1, String obj2) {#op-Equality-com.aspose.font.MultiLanguageString-java.lang.String-}
```
public static boolean op_Equality(MultiLanguageString obj1, String obj2)
```


Eşitlik operatörü uygulaması.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj1 | [MultiLanguageString](../../com.aspose.font/multilanguagestring) | karşılaştırılacak ilk nesne |
| obj2 | java.lang.String | karşılaştırılacak ikinci nesne |

**Returns:**
boolean - karşılaştırma sonucu
### op_Equality(String obj1, MultiLanguageString obj2) {#op-Equality-java.lang.String-com.aspose.font.MultiLanguageString-}
```
public static boolean op_Equality(String obj1, MultiLanguageString obj2)
```


Eşitlik operatörü uygulaması.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj1 | java.lang.String | karşılaştırılacak dize |
| obj2 | [MultiLanguageString](../../com.aspose.font/multilanguagestring) | karşılaştırılacak çok dilli dize |

**Returns:**
boolean - karşılaştırma sonucu
### op_Inequality(MultiLanguageString obj1, String obj2) {#op-Inequality-com.aspose.font.MultiLanguageString-java.lang.String-}
```
public static boolean op_Inequality(MultiLanguageString obj1, String obj2)
```


Eşitsizlik operatörü uygulaması.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj1 | [MultiLanguageString](../../com.aspose.font/multilanguagestring) | karşılaştırılacak dize |
| obj2 | java.lang.String | karşılaştırılacak çok dilli dize |

**Returns:**
boolean - karşılaştırma sonucu
### op_Inequality(String obj1, MultiLanguageString obj2) {#op-Inequality-java.lang.String-com.aspose.font.MultiLanguageString-}
```
public static boolean op_Inequality(String obj1, MultiLanguageString obj2)
```


Eşitsizlik operatörü uygulaması.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj1 | java.lang.String | karşılaştırılacak dize |
| obj2 | [MultiLanguageString](../../com.aspose.font/multilanguagestring) | karşılaştırılacak çok dilli dize |

**Returns:**
boolean - karşılaştırma sonucu
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

