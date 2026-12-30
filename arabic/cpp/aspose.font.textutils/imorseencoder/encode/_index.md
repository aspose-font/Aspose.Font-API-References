---
title: "Aspose::Font::TextUtils::IMorseEncoder::Encode method"
linktitle: "Encode"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::TextUtils::IMorseEncoder::Encode method. يقوم بترميز النص بشفرة مورس. يتم استخدام التحليل الاستدلالي لحساب الأبجدية للنص المدخل. يتم اختيار الأبجدية بناءً على الكلمة الأولى في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.textutils/imorseencoder/encode/
---
## IMorseEncoder::Encode(const System::String\&, char16_t, char16_t) method


يقوم بتشفير النص باستخدام شفرة مورس. يتم استخدام التحليل الاستدلالي لحساب أبجدية النص المدخل. يتم اختيار الأبجدية بناءً على الكلمة الأولى.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseEncoder::Encode(const System::String &text, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| نص | const System::String\& | النص المراد ترميزه بشفرة مورس |
| inputSeparator | char16_t | الرمز المستخدم لفصل الكلمات في النص المدخل |
| outputSeparator | char16_t | الرمز المستخدم لفصل الكلمات في النص المشفر |

### ReturnValue

النص المشفر، مثال "... --- ..." للنص المدخل "SOS"

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [IMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IMorseEncoder::Encode(const System::String\&, MorseAlphabets, char16_t, char16_t) method


يقوم بتشفير النص باستخدام شفرة مورس.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseEncoder::Encode(const System::String &text, MorseAlphabets alphabet, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| نص | const System::String\& | النص المراد ترميزه بشفرة مورس |
| الأبجدية | MorseAlphabets | أبجدية شيفرة مورس |
| inputSeparator | char16_t | الرمز المستخدم لفصل الكلمات في النص المدخل |
| outputSeparator | char16_t | الرمز المستخدم لفصل الكلمات في النص المشفر |

### ReturnValue

النص المشفر، مثال "... --- ..." للنص المدخل "SOS"

## انظر أيضًا

* Class [String](../../../system/string/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
