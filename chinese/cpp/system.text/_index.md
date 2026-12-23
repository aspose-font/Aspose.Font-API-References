---
title: "System::Text 命名空间"
linktitle: "System::Text"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text 命名空间。"
type: docs
weight: 7200
url: /zh/cpp/system.text/
---



## 类

| 类 | 描述 |
| --- | --- |
| [ASCIIEncoding](./asciiencoding/) | 表示 ASCII 编码。此类的对象只能使用 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 new 运算符创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [CodePagesEncodingProvider](./codepagesencodingprovider/) | 表示提供特定代码页编码的编码提供程序。 |
| [Decoder](./decoder/) | 将字节序列解码为字符序列。此类的对象只能使用 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 new 运算符创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [DecoderExceptionFallback](./decoderexceptionfallback/) | 提供抛出异常的回退策略。此类的对象只能使用 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 new 运算符创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [DecoderExceptionFallbackBuffer](./decoderexceptionfallbackbuffer/) | [Buffer](../system/buffer/) 用于抛出异常的解码回退策略。实际上不存储任何内容，而是直接抛出。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [DecoderFallback](./decoderfallback/) | 提供用于处理解码错误的回退 API。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [DecoderFallbackBuffer](./decoderfallbackbuffer/) | 提供用于回退实现的缓冲区。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [DecoderReplacementFallback](./decoderreplacementfallback/) | 提供将错误符号替换为存根的回退策略。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [DecoderReplacementFallbackBuffer](./decoderreplacementfallbackbuffer/) | [Buffer](../system/buffer/) 用于替换解码回退策略。 |
| [Encoder](./encoder/) | 将编码字符序列封装为字节序列。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncoderExceptionFallback](./encoderexceptionfallback/) | 提供抛出异常的回退策略。此类的对象只能使用 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 new 运算符创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncoderExceptionFallbackBuffer](./encoderexceptionfallbackbuffer/) | [Buffer](../system/buffer/) 用于抛出异常的编码回退策略。实际上不存储任何内容，而是直接抛出。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncoderFallback](./encoderfallback/) | 提供用于处理编码错误的回退 API。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncoderFallbackBuffer](./encoderfallbackbuffer/) | 提供用于回退实现的缓冲区。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncoderReplacementFallback](./encoderreplacementfallback/) | 提供将错误符号替换为存根的回退策略。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncoderReplacementFallbackBuffer](./encoderreplacementfallbackbuffer/) | [Buffer](../system/buffer/) 用于替换编码回退策略。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [Encoding](./encoding/) | [Encoding](./encoding/) 服务。 |
| [EncodingDecoder](./encodingdecoder/) | [Decoder](./decoder/) 使用编码对象进行解码。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncodingEncoder](./encodingencoder/) | [Encoder](./encoder/) 使用编码对象进行编码。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncodingInfo](./encodinginfo/) | 关于编码的简要信息。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [EncodingProvider](./encodingprovider/) | 表示提供字符编码信息的编码提供程序的基类。 |
| [ICUDecoder](./icudecoder/) | [Decoder](./decoder/) 使用 ICU 进行解码。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [ICUEncoder](./icuencoder/) | [Encoder](./encoder/) 使用 ICU 进行编码。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [ICUEncoding](./icuencoding/) | 基于 ICU 的编码实现。仅供内部使用。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [Latin1Encoding](./latin1encoding/) | Latin1 编码支持。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [StringBuilder](./stringbuilder/) | [Buffer](../system/buffer/) 用于逐段累积字符串。此类型既可以作为值类型在栈上分配，也可以使用 [System::MakeObject()](../system/makeobject/) 函数在堆上分配。对象分配后，切勿混用这两种情况：对栈分配对象使用 [SmartPtr](../system/smartptr/) 指针是严格禁止的。 |
| [UnicodeEncoding](./unicodeencoding/) | [Unicode](../system.text.unicode/) 编码。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [UTF32Encoding](./utf32encoding/) | UTF-32 编码。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [UTF7Encoding](./utf7encoding/) | UTF-7 编码。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [UTF8Encoding](./utf8encoding/) | UTF-8 编码。此类的对象应仅通过 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [ValueStringBuilder](./valuestringbuilder/) |  |
## Enums

| 枚举 | 描述 |
| --- | --- |
| [NormalizationForm](./normalizationform/) | 定义如何规范化 [Unicode](../system.text.unicode/) 字符串。 |
## Typedefs

| 类型定义 | 描述 |
| --- | --- |
| [DecoderFallbackException](./decoderfallbackexception/) |  |
| [EncoderFallbackException](./encoderfallbackexception/) |  |
| [ICUEncodingPtr](./icuencodingptr/) | ICU 编码指针。 |
