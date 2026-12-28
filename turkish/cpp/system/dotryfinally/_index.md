---
title: "System::DoTryFinally metodu"
linktitle: "YapDenemeSonunda"
second_title: "Aspose.Font C++ için"
description: "System::DoTryFinally metodu. C#''nin try[-catch]-finally ifadesinin davranışını taklit eden tek fonksiyon. C#''nin try[-catch]-finally ifadesinin çevirisi sırasında çevirmenin finally_statement_as_lambda seçeneği true olarak ayarlandığında, ifade bu metodun çağrısına dönüştürülür. Bu aşırı yük, try[-catch]-finally ifadesinin try[-catch] kısmını uygulayan fonksiyon nesnesinin dönüş değerinin C++'da bool& olduğu durumları ele alır."
type: docs
weight: 18100
url: /tr/cpp/system/dotryfinally/
---
## System::DoTryFinally(T\&&, F\&&) method


C#'s try[-catch]-finally ifadesinin davranışını taklit eden tek fonksiyon. C#'s try[-catch]-finally ifadesinin çevirisi sırasında çevirmenin finally_statement_as_lambda seçeneği true olarak ayarlandığında, ifade bu metodun çağrısına dönüştürülür. Bu aşırı yük, try[-catch]-finally ifadesinin try[-catch] kısmını uygulayan fonksiyon nesnesinin dönüş değerinin bool& olduğu durumu ele alır.

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_nonovoid_boolref<T>::value, std::optional<Details::ResultOf<T, bool &>>> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| Parametre | Açıklama |
| --- | --- |
| T | Emüle edilen try[-catch]-finally ifadesinin try[-catch] kısmını uygulayan fonksiyon nesnesinin tipi |
| F | Emüle edilen try[-catch]-finally ifadesinin finally kısmını uygulayan fonksiyon nesnesinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tryBlock | T\&& | Emüle edilen try[-catch]-finally statemet'in try[-catch] kısmının uygulanmasını içeren gövdeye sahip fonksiyon nesnesi |
| finallyBlock | F\&& | Emüle edilen try[-catch]-finally ifadesinin finally kısmının uygulanmasını içeren gövdeye sahip fonksiyon nesnesi |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::DoTryFinally(T\&&, F\&&) method


Tek fonksiyon, C#'ın try[-catch]-finally ifadesinin davranışını taklit eder. C#'ın try[-catch]-finally ifadesi, çevirmenin finally_statement_as_lambda seçeneği true olarak ayarlandığında, bu yöntem çağrısına dönüştürülür. Bu aşırı yükleme, try[-catch]-finally ifadesinin try[-catch] kısmını uygulayan fonksiyon nesnesinin dönüş değerinin bool olduğu durumu ele alır.

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_void_boolref<T>::value, bool> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| Parametre | Açıklama |
| --- | --- |
| T | Emüle edilen try[-catch]-finally ifadesinin try[-catch] kısmını uygulayan fonksiyon nesnesinin tipi |
| F | Emüle edilen try[-catch]-finally ifadesinin finally kısmını uygulayan fonksiyon nesnesinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tryBlock | T\&& | Emüle edilen try[-catch]-finally statemet'in try[-catch] kısmının uygulanmasını içeren gövdeye sahip fonksiyon nesnesi |
| finallyBlock | F\&& | Emüle edilen try[-catch]-finally ifadesinin finally kısmının uygulanmasını içeren gövdeye sahip fonksiyon nesnesi |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::DoTryFinally(T\&&, F\&&) method


Tek fonksiyon, C#'ın try[-catch]-finally ifadesinin davranışını taklit eder. C#'ın try[-catch]-finally ifadesi, çevirmenin finally_statement_as_lambda seçeneği true olarak ayarlandığında, bu yöntem çağrısına dönüştürülür.

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_void_void<T>::value> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| Parametre | Açıklama |
| --- | --- |
| T | Emüle edilen try[-catch]-finally ifadesinin try[-catch] kısmını uygulayan fonksiyon nesnesinin tipi |
| F | Emüle edilen try[-catch]-finally ifadesinin finally kısmını uygulayan fonksiyon nesnesinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tryBlock | T\&& | Emüle edilen try[-catch]-finally statemet'in try[-catch] kısmının uygulanmasını içeren gövdeye sahip fonksiyon nesnesi |
| finallyBlock | F\&& | Emüle edilen try[-catch]-finally ifadesinin finally kısmının uygulanmasını içeren gövdeye sahip fonksiyon nesnesi |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
