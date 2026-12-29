---
title: "méthode System::Text::Unicode::Utf8::FromUtf16"
linktitle: "FromUtf16"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Text::Unicode::Utf8::FromUtf16. Convertit une tranche de caractères UTF-16 en une tranche d'octets UTF-8 en C++."
type: docs
weight: 100
url: /fr/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


Convertit une plage de caractères UTF-16 en une plage d'octets UTF-8.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| source | ReadOnlySpan\<char16_t\> | Les caractères source UTF-16. |
| destination | Span\<uint8_t\> | Le tampon de destination pour les octets UTF-8. |
| charsRead | int32_t\& | Le nombre de caractères source consommés. |
| bytesWritten | int32_t\& | Le nombre d'octets de destination écrits. |
| replaceInvalidSequences | bool | Indique s'il faut remplacer les séquences invalides par le caractère de remplacement. |
| isFinalBlock | bool | Indique s'il s'agit du dernier bloc d'entrée. |

### ReturnValue

L'état de l'opération.

## Voir aussi

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
