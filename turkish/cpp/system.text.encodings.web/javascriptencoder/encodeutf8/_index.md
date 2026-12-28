---
title: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 metodu"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font C++ için"
description: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 metodu. C++'da bir UTF-8 giriş aralığını UTF-8 hedef aralığına kaçırır."
type: docs
weight: 300
url: /tr/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


Bir UTF-8 giriş aralığını UTF-8 hedef aralığına kaçırır.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Kaynak UTF-8 metni. |
| destination | Span\<uint8_t\> | Kaçırılmış çıktının hedef tamponu. |
| bytesConsumed | int32_t\& | Tüketilen kaynak bayt sayısı. |
| bytesWritten | int32_t\& | Yazılan hedef bayt sayısı. |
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
