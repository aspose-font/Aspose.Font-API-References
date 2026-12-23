---
title: "System::Text::Encodings::Web::JavaScriptEncoder 类"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder 类。表示用于转义在 C++ 中直接嵌入到 JavaScript 或 JSON 字符串文字中不安全的字符的 JavaScript/JSON 文本编码器。"
type: docs
weight: 100
url: /zh/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


表示用于转义不安全直接嵌入 JavaScript 或 JSON 字符串文字中的字符的 JavaScript/JSON 文本编码器。

```cpp
class JavaScriptEncoder : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | 将 UTF-16 输入跨度转义为 UTF-16 目标跨度。 |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | 将 UTF-8 输入跨度转义为 UTF-8 目标跨度。 |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | 查找需要转义的第一个 UTF-16 字符的索引。 |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | 查找需要转义的第一个 UTF-8 字节的索引。 |
| static [get_Default](./get_default/)() | 返回默认编码器的共享实例。 |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | 在默认或宽松模式下构造编码器。 |
## 备注


提供两种模式：* 默认编码器将所有非 ASCII 字符和 HTML 敏感字符转义为 \\uXXXX；
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
