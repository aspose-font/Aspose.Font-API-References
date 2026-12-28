---
title: "System::Text::Encodings::Web::JavaScriptEncoder::Encode metodu"
linktitle: "Encode"
second_title: "Aspose.Font C++ için"
description: "System::Text::Encodings::Web::JavaScriptEncoder::Encode metodu. C++'da bir UTF-16 giriş aralığını UTF-16 hedef aralığına kaçış karakteri ekleyerek dönüştürür."
type: docs
weight: 200
url: /tr/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


Bir UTF-16 giriş aralığını UTF-16 hedef aralığına kaçırır.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| text | ReadOnlySpan\<char16_t\> | Kaynak UTF-16 metni. |
| destination | Span\<char16_t\> | Kaçırılmış çıktının hedef tamponu. |
| charsConsumed | int32_t\& | Tüketilen kaynak karakter sayısı. |
| charsWritten | int32_t\& | Yazılan hedef karakter sayısı. |
| isFinalBlock | bool | Bunun girişin son bloğu olup olmadığı. |

### ReturnValue

İşlem durumu.

## Ayrıca Bakınız

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
