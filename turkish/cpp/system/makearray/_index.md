---
title: "System::MakeArray metodu"
linktitle: "DiziOluştur"
second_title: "Aspose.Font C++ için"
description: "System::MakeArray metodu. C++'ta belirtilen argümanları yapıcıya geçirerek yeni bir Array nesnesi oluşturan bir fabrika işlevi."
type: docs
weight: 25900
url: /tr/cpp/system/makearray/
---
## System::MakeArray(Args\&&...) method


Belirtilen argümanları yapıcıya geçirerek yeni bir [Array](../array/) nesnesi oluşturan bir fabrika işlevi.

```cpp
template<class T,class...> ArrayPtr<T> System::MakeArray(Args &&... args)
```


| Parametre | Açıklama |
| --- | --- |
| T | Fonksiyonun oluşturduğu [Array](../array/) nesnesinin eleman tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| args | Args\&&... | Oluşturulan [Array](../array/) nesnesinin yapıcısına geçirilen argümanlar |

### ReturnValue

Oluşturulan [Array](../array/) nesnesine işaret eden bir akıllı işaretçi

## Ayrıca Bakınız

* Typedef [ArrayPtr](../arrayptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeArray(Integral, Args\&&...) method


Belirtilen argümanları yapıcıya geçirerek yeni bir [Array](../array/) nesnesi oluşturan bir fabrika işlevi.

```cpp
template<class T,class Integral,class...> std::enable_if<std::is_integral<Integral>::value, ArrayPtr<T>>::type System::MakeArray(Integral size, Args &&... args)
```


| Parametre | Açıklama |
| --- | --- |
| T | Fonksiyonun oluşturduğu [Array](../array/) nesnesinin eleman tipi |
| Tamsayı | Dizi boyutunun tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| size | Tamsayı | Oluşturulan dizinin boyutu. |
| args | Args\&&... | Oluşturulan [Array](../array/) nesnesinin yapıcısına geçirilen argümanlar |

### ReturnValue

Oluşturulan [Array](../array/) nesnesine işaret eden bir akıllı işaretçi

## Ayrıca Bakınız

* Typedef [ArrayPtr](../arrayptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeArray(std::initializer_list\<T\>) method


Belirtilen başlatma listesindeki elemanlarla yeni bir [Array](../array/) nesnesi oluşturan, onu dolduran ve [Array](../array/) nesnesine işaret eden bir akıllı işaretçi döndüren bir fabrika işlevi.

```cpp
template<typename T> ArrayPtr<T> System::MakeArray(std::initializer_list<T> init)
```


| Parametre | Açıklama |
| --- | --- |
| T | Fonksiyonun oluşturduğu [Array](../array/) nesnesinin eleman tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| init | std::initializer_list\<T\> | Diziyi doldurmak için elemanları içeren başlatma listesi |

### ReturnValue

Oluşturulan [Array](../array/) nesnesine işaret eden bir akıllı işaretçi

## Ayrıca Bakınız

* Typedef [ArrayPtr](../arrayptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
