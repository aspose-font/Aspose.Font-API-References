---
title: "System::Array::ConvertAll metodu"
linktitle: "ConvertAll"
second_title: "Aspose.Font C++ için"
description: "System::Array::ConvertAll metodu. C++'da belirtilen dönüştürücü temsilcisi kullanılarak belirtilen diziden öğeleri **OutputType** tipine dönüştüren yeni bir Array nesnesi oluşturur ve doldurur."
type: docs
weight: 5000
url: /tr/cpp/system/array/convertall/
---
## Array::ConvertAll(ArrayPtr\<InputType\>, Converter\<InputType, OutputType\>) method


Belirtilen dönüştürücü temsilcisi kullanılarak belirtilen diziden öğeleri **OutputType** tipine dönüştüren yeni bir [Array](../) nesnesi oluşturur ve doldurur.

```cpp
template<typename InputType,typename OutputType> static ArrayPtr<OutputType> System::Array<T>::ConvertAll(ArrayPtr<InputType> input_array, Converter<InputType, OutputType> converter)
```


| Parametre | Açıklama |
| --- | --- |
| InputType | Giriş dizisinin öğelerinin tipi |
| OutputType | Sonuç dizisinin öğelerinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| input_array | ArrayPtr\<InputType\> | Bir [Array](../) nesnesi |
| converter | Converter\<InputType, OutputType\> | Giriş dizisinin her bir öğesini **OutputType** tipine eşdeğer değerlere dönüştürmek için kullanılan bir [Converter](../../converter/) nesnesi |

### ReturnValue

**input_array** değerlerine eşdeğer **OutputType** tipinde değerler içeren yeni bir dizi

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Converter](../../converter/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::ConvertAll(ArrayPtr\<InputType\>, std::function\<OutputType(InputType)>) method


Belirtilen dönüştürücü fonksiyon nesnesi kullanılarak belirtilen diziden öğeleri **OutputType** tipine dönüştüren yeni bir [Array](../) nesnesi oluşturur ve doldurur.

```cpp
template<typename InputType,typename OutputType> static ArrayPtr<OutputType> System::Array<T>::ConvertAll(ArrayPtr<InputType> input_array, std::function<OutputType(InputType)> converter)
```


| Parametre | Açıklama |
| --- | --- |
| InputType | Giriş dizisinin öğelerinin tipi |
| OutputType | Sonuç dizisinin öğelerinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| input_array | ArrayPtr\<InputType\> | Bir [Array](../) nesnesi |
| dönüştürücü | std::function\<OutputType(InputType)> | Giriş dizisinin her bir öğesini **OutputType** tipine eşdeğer değerlere dönüştürmek için kullanılan bir fonksiyon nesnesi |

### ReturnValue

**input_array** değerlerine eşdeğer **OutputType** tipinde değerler içeren yeni bir dizi

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
