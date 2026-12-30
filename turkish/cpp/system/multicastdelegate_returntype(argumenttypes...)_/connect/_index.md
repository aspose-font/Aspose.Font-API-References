---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::connect yöntemi. Belirtilen temsilciyi C++'ta koleksiyona ekler."
linktitle: "bağlan"
second_title: "Aspose.Font C++ için"
description: "Koleksiyona eklenecek temsilci"
type: docs
weight: 400
url: /tr/cpp/system/multicastdelegate_returntype(argumenttypes...)_/connect/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(Callback) method


Belirtilen delegeyi koleksiyona ekler.

```cpp
MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(Callback callback)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| geri arama | Callback | Temsilci koleksiyonuna eklenecek statik olmayan yöntemin türü |

### ReturnValue

Kendine bir referans

## Ayrıca Bakınız

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*, ClassType *) method


Belirtilen nesnenin belirtilen statik olmayan metodunu delegeler koleksiyonuna ekler.

```cpp
template<class MemberType,class ClassType> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*member, ClassType *obj)
```


| Parametre | Açıklama |
| --- | --- |
| MemberType | Temsilciye eklenecek nesne yönteminin türü |
| ClassType | Temsilci koleksiyonuna eklenecek nesne üye yöntemine bir işaretçi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| üye | MemberType ClassType::* | Belirtilen nesnenin statik olmayan yöntemine bir işaretçi |
| obj | ClassType * | Temsilci koleksiyonuna eklenecek nesne yönteminin türü |

### ReturnValue

Kendine bir referans

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*, const SharedPtr\<ClassType\>\&) method


Belirtilen nesnenin belirtilen statik olmayan metodunu delegeler koleksiyonuna ekler.

```cpp
template<class MemberType,class ClassType> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*member, const SharedPtr<ClassType> &obj)
```


| Parametre | Açıklama |
| --- | --- |
| MemberType | Temsilciye eklenecek nesne yönteminin türü |
| ClassType | Temsilci koleksiyonuna eklenecek nesne üye yöntemine bir paylaşımlı işaretçi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| üye | MemberType ClassType::* | Belirtilen nesnenin statik olmayan yöntemine bir işaretçi |
| obj | const SharedPtr\<ClassType\>\& | Temsilci koleksiyonuna eklemek için MulticastDelegate sınıfının bir örneği |

### ReturnValue

Kendine bir referans

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MulticastDelegate\&) method


Belirtilen MulticastDelegate nesnesini delegeler koleksiyonuna ekler.

```cpp
MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MulticastDelegate &other)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | MulticastDelegate\& | Belirtilen fonksiyon nesnesini temsilci koleksiyonuna ekler. Fonksiyon nesnesi, koleksiyona eklenmeden önce [Callback](../callback/) temsilci türüne dönüştürülür. |

### ReturnValue

Kendine bir referans

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(std::function\<R(Args...)>) method


R

```cpp
template<class R,class...> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(std::function<R(Args...)> f)
```


| Parametre | Açıklama |
| --- | --- |
| Koleksiyona eklenecek fonksiyon nesnesinin dönüş türü | Koleksiyona eklenecek fonksiyon nesnesinin argüman listesi |
| Argümanlar | std::function\<R(Args...)> |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| f | Koleksiyona eklenecek fonksiyon nesnesi | Koleksiyona eklemek için fonksiyon nesnesi |

### ReturnValue

Kendine bir referans

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(T\&&) method


Belirtilen geçici MulticastDelegate nesnesinin delegelerini delegeler koleksiyonuna ekler. Bir dönüşümün sonucunu olayın delegesi tipine bağlamaya izin verir, ör. connect(static_cast<Handler>(lambda)), bu da 'event += ((a, b) => ...)' gibi C# kodunun çevrildiği şeklidir.

```cpp
template<class T,typename std::enable_if< std::is_same< T, MulticastDelegate >::value, int >::type> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(T &&other)
```


| Parametre | Açıklama |
| --- | --- |
| T | Tam olarak MulticastDelegate (yalnızca rvalue) olmalıdır; diğer çağrılabilirlerin hâlâ [connect(Callback)](./) adresine çözülmesi için kısıtlanmıştır |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | T\&& | Delege koleksiyonuna eklemek için MulticastDelegate sınıfının geçici bir örneği |

### ReturnValue

Kendine bir referans

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
