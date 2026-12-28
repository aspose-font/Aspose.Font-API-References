---
title: "System::Text::Unicode::Utf8::FromUtf16 yöntemi"
linktitle: "FromUtf16"
second_title: "Aspose.Font C++ için"
description: "System::Text::Unicode::Utf8::FromUtf16 yöntemi. Bir UTF-16 karakter aralığını C++'ta bir UTF-8 bayt aralığına dönüştürür."
type: docs
weight: 100
url: /tr/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


UTF-16 karakter aralığını UTF-8 bayt aralığına dönüştürür.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kaynak | ReadOnlySpan\<char16_t\> | UTF-16 kaynak karakterleri. |
| destination | Span\<uint8_t\> | UTF-8 baytları için hedef tampon. |
| charsRead | int32_t\& | Tüketilen kaynak karakter sayısı. |
| bytesWritten | int32_t\& | Yazılan hedef bayt sayısı. |
| replaceInvalidSequences | bool | Geçersiz dizileri yerine koyma karakteriyle değiştirip değiştirilmeyeceği. |
| isFinalBlock | bool | Bunun girişin son bloğu olup olmadığı. |

### ReturnValue

İşlem durumu.

## Ayrıca Bakınız

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
