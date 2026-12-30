---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate method"
linktitle: "MulticastDelegate"
second_title: "Aspose.Font C++ için"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate method. C++'de boş bir koleksiyon oluşturur."
type: docs
weight: 100
url: /tr/cpp/system/multicastdelegate_returntype(argumenttypes...)_/multicastdelegate/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate() method


Boş bir koleksiyon oluşturur.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate()
```

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback\&&) method


Bir örnek oluşturur ve belirtilen delege'i delege koleksiyonuna ekler.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback &&initial)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| başlangıç | Callback\&& | Temsilci koleksiyonuna eklemek için bir temsilci |

## Ayrıca Bakınız

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate\&) method


Delege koleksiyonunun yüzeysel bir kopyasını gerçekleştirir.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate &o)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| o | const MulticastDelegate\& | MulticastDelegate sınıfının, temsilcilerin koleksiyonunu kopyalamak için bir örnek. |

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(F\&&) method


Bir örnek oluşturur ve belirtilen çağrılabilir nesneyi delege koleksiyonuna ekler. Lambda ifadelerini, fonktörleri ve std::function<ReturnType(ArgumentTypes...)> tipine dönüştürülebilen herhangi bir çağrılabilir nesneyi kabul eder.

```cpp
template<class F,typename std::enable_if< !std::is_same< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_convertible< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_same< typename std::decay< F >::type, std::nullptr_t >::value &&std::is_convertible< decltype(std::declval< typename std::decay< F >::type & >()(std::declval< ArgumentTypes >()...)), ReturnType >::value,int,::type> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(F &&arg)
```


| Parametre | Açıklama |
| --- | --- |
| F | Çağırılabilir nesnenin türü; temsilcinin argüman listesiyle çağrılabilir olmalı ve temsilcinin dönüş türüne dönüştürülebilir bir değer döndürmelidir. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg | F\&& | Temsilci koleksiyonuna eklenecek bir çağırılabilir nesne |

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate\&&) method


Taşıma yapıcı.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate &&o) noexcept
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| o | MulticastDelegate\&& | MulticastDelegate sınıfının, temsilcilerin koleksiyonunu taşımak için bir örnek. |

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function\<ReturnType(ArgumentTypes...)>) method


Bir örnek oluşturur ve belirtilen değeri delege koleksiyonuna ekler.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function<ReturnType(ArgumentTypes...)> arg)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg | std::function\<ReturnType(ArgumentTypes...)> | Temsilci koleksiyonuna eklenecek değerin türü; tür, [Callback](../callback/) türüne dönüştürülebilir olmalıdır. |

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t) method


Varsayılan yapıcıya eşdeğerdir.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t)
```

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(T) method


Bir örnek oluşturur ve belirtilen değeri delege koleksiyonuna ekler.

```cpp
template<class T,typename> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(T arg)
```


| Parametre | Açıklama |
| --- | --- |
| T | System::MulticastDelegate< ReturnType(ArgumentTypes...)>::connect method |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg | T | Temsilci koleksiyonuna eklenecek değerin türü; tür, [Callback](../callback/) türüne dönüştürülebilir olmalıdır. |

## Ayrıca Bakınız

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
