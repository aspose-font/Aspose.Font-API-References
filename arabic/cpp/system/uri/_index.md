---
title: "فئة System::Uri"
linktitle: "Uri"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Uri. معرف مورد موحد. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال في التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 7600
url: /ar/cpp/system/uri/
---
## Uri class


معرف مورد موحد. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال في التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class Uri : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [CheckHostName](./checkhostname/)(String) | يحدد نوع اسم المضيف المحدد. |
| static [CheckSchemeName](./checkschemename/)(const String\&) | يحدد ما إذا كان المخطط المحدد صالحاً. |
| static [Compare](./compare/)(const SharedPtr\<Uri\>\&, const SharedPtr\<Uri\>\&, UriComponents, UriFormat, StringComparison) | يقارن الكائنات [Uri](./) المحددة باستخدام قواعد المقارنة المحددة. |
| [Equals](./equals/)(SharedPtr\<Object\>) override | يحدد ما إذا كانت عناوين URI التي يمثلها الكائن الحالي والكائن المحدد متساوية. |
| static [EscapeDataString](./escapedatastring/)(const String\&) | يحوّل سلسلة إلى تمثيلها المُهَرَّب. |
| static [EscapeUriString](./escapeuristring/)(const String\&) | يحوّل سلسلة URI إلى تمثيلها المُهَرَّب. |
| static [FromHex](./fromhex/)(char16_t) | يحصل على القيمة العشرية للرقم السداسي العشري. |
| [get_AbsolutePath](./get_absolutepath/)() const | يرجع المسار المطلق للـ URI. |
| [get_AbsoluteUri](./get_absoluteuri/)() const | يرجع الـ URI المطلق. |
| [get_Authority](./get_authority/)() const | يرجع اسم المضيف ورقم المنفذ للخادم. |
| [get_DnsSafeHost](./get_dnssafehost/)() const | يرجع اسم مضيف غير مُهَرَّب. |
| [get_Fragment](./get_fragment/)() const | يرجع الجزء المُهَرَّب من الـ URI. |
| [get_Host](./get_host/)() const | يرجع اسم المضيف. |
| [get_HostNameType](./get_hostnametype/)() const | يرجع نوع اسم المضيف. |
| [get_IdnHost](./get_idnhost/)() const | يرجع اسم نطاق دولي للمضيف. |
| [get_IsAbsoluteUri](./get_isabsoluteuri/)() const | يحدد ما إذا كان URI الممثل بواسطة الكائن الحالي مطلقًا. |
| [get_IsDefaultPort](./get_isdefaultport/)() const | يحدد ما إذا كان URI الممثل بواسطة الكائن الحالي يحتوي على المنفذ الافتراضي لمخطط URI. |
| [get_IsFile](./get_isfile/)() const | يحدد ما إذا كان URI الممثل بواسطة الكائن الحالي ملفًا. |
| [get_IsLoopback](./get_isloopback/)() const | يحدد ما إذا كان URI الممثل بواسطة الكائن الحالي يشير إلى مضيف محلي. |
| [get_IsUnc](./get_isunc/)() const | يحدد ما إذا كان URI الممثل بواسطة الكائن الحالي مسار UNC. |
| [get_LocalPath](./get_localpath/)() const | يرجع تمثيل نظام التشغيل لاسم الملف المشار إليه بواسطة URI الممثل بواسطة الكائن الحالي. |
| [get_OriginalString](./get_originalstring/)() const | يرجع سلسلة URI التي تم تمريرها إلى المُنشئ عندما تم إنشاء الكائن الحالي. |
| [get_PathAndQuery](./get_pathandquery/)() const | يرجع مسارًا مطلقًا ومكوّنات الاستعلام لـ URI الممثل بواسطة الكائن الحالي مفصولة بعلامة سؤال (؟). |
| [get_Port](./get_port/)() const | يرجع رقم المنفذ لـ URI الممثل بواسطة الكائن الحالي. |
| [get_Query](./get_query/)() const | يرجع معلومات الاستعلام المتضمنة في URI الممثل بواسطة الكائن الحالي. |
| [get_Scheme](./get_scheme/)() const | يرجع مخطط URI الممثل بواسطة الكائن الحالي. |
| [get_Segments](./get_segments/)() const | يرجع مصفوفة من السلاسل التي تحتوي على مقاطع المسار لـ URI الممثل بواسطة الكائن الحالي. |
| [get_UserEscaped](./get_userescaped/)() const | يحدد ما إذا كانت سلسلة URI التي تم تمريرها إلى مُنشئ الكائن الحالي مُهربة بالكامل. |
| [get_UserInfo](./get_userinfo/)() const | يرجع اسم مستخدم وكلمة مرور ومعلومات مستخدم أخرى مرتبطة بـ URI الممثل بواسطة الكائن الحالي. |
| [GetComponents](./getcomponents/)(UriComponents, UriFormat) const | يرجع المكوّنات المحددة لـ URI الممثل بواسطة الكائن الحالي باستخدام الهروب المحدد. |
| [GetHashCode](./gethashcode/)() const override | يحصل على رمز التجزئة لـ URI. |
| [GetLeftPart](./getleftpart/)(UriPartial) | يرجع الجزء المحدد من URI الممثل بواسطة الكائن الحالي. |
| static [HexEscape](./hexescape/)(char16_t) | يرجع ما يعادل سداسي عشري للحرف المحدد. |
| static [HexUnescape](./hexunescape/)(const String\&, int32_t\&) | يحوّل التمثيل السداسي العشري المحدد لحرف إلى حرف. |
| [IsBaseOf](./isbaseof/)(const SharedPtr\<Uri\>\&) const | يحدد ما إذا كان URI الممثل بواسطة الكائن [Uri](./) الحالي هو قاعدة URI الممثل بواسطة كائن [Uri](./) المحدد. |
| static [IsHexDigit](./ishexdigit/)(char16_t) | يحدد ما إذا كان الحرف المحدد يمثل رقمًا سداسيًا عشريًا صالحًا. |
| static [IsHexEncoding](./ishexencoding/)(const String\&, int32_t) | يحدد ما إذا كان حرف في السلسلة المحددة في الموضع المحدد مُشفَّرًا سداسيًا عشريًا. |
| [IsWellFormedOriginalString](./iswellformedoriginalstring/)() const | يشير إلى ما إذا كانت السلسلة المستخدمة لإنشاء هذا [Uri](./) صالحة ولا تحتاج إلى مزيد من الهروب. |
| static [IsWellFormedUriString](./iswellformeduristring/)(const String\&, UriKind) | يحدد ما إذا كانت السلسلة المحددة URI صالحة. |
| [MakeRelative](./makerelative/)(const SharedPtr\<Uri\>\&) | يحدد الفرق بين مثيلتين من [Uri](./). |
| [MakeRelativeUri](./makerelativeuri/)(const SharedPtr\<Uri\>\&) | يحدد الفرق بين عناوين URI التي تمثلها الكائنات [Uri](./) الحالية والمحددة. |
| [ToString](./tostring/)() const override | يرجع تمثيل السلسلة للـ URI الذي تمثله الكائن الحالي. |
| static [TryCreate](./trycreate/)(const String\&, UriKind, SharedPtr\<Uri\>\&) | ينشئ كائنًا من نوع [Uri](./) يمثل الـ URI المحدد؛ يُحدِّد معامل نوع الـ URI. |
| static [TryCreate](./trycreate/)(const SharedPtr\<Uri\>\&, const String\&, SharedPtr\<Uri\>\&) | ينشئ كائنًا من نوع [Uri](./) من الكائن [Uri](./) المحدد الذي يمثل الـ URI الأساسي وتمثيل السلسلة للـ URI النسبي. |
| static [TryCreate](./trycreate/)(const SharedPtr\<Uri\>\&, const SharedPtr\<Uri\>\&, SharedPtr\<Uri\>\&) | ينشئ كائنًا من نوع [Uri](./) من الـ URI الأساسي والـ URI النسبي المحددين. |
| static [UnescapeDataString](./unescapedatastring/)(const String\&) | يفكّ تشفير السلسلة المُهَرَّبة المحددة. |
| [Uri](./uri/)(const String\&) | ينشئ كائنًا من نوع [Uri](./) يمثل الـ URI المحدد. |
| [Uri](./uri/)(const String\&, bool) | ينشئ كائنًا من نوع [Uri](./) يمثل الـ URI المحدد؛ يُحدِّد معامل ما إذا كان يجب تشفير الـ URI. |
| [Uri](./uri/)(const SharedPtr\<Uri\>\&, const String\&, bool) | ينشئ كائنًا من نوع [Uri](./) من الكائن [Uri](./) المحدد الذي يمثل الـ URI الأساسي وتمثيل السلسلة للـ URI النسبي؛ يُحدِّد معامل ما إذا كان يجب تشفير الـ URI. |
| [Uri](./uri/)(const String\&, UriKind) | ينشئ كائنًا من نوع [Uri](./) يمثل الـ URI المحدد؛ يُحدِّد معامل نوع الـ URI. |
| [Uri](./uri/)(const SharedPtr\<Uri\>\&, const String\&) | ينشئ كائنًا من نوع [Uri](./) من الـ URI الأساسي والـ URI النسبي المحددين. |
| [Uri](./uri/)(const SharedPtr\<Uri\>\&, const SharedPtr\<Uri\>\&) | ينشئ كائنًا من نوع [Uri](./) من الـ URI الأساسي والـ URI النسبي المحددين. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [SchemeDelimiter](./schemedelimiter/) | يحدد الأحرف التي تفصل مخطط بروتوكول الاتصال عن جزء العنوان في [Uri](./). |
| static [UriSchemeFile](./urischemefile/) | يحدد أن [Uri](./) هو مؤشر إلى ملف. |
| static [UriSchemeFtp](./urischemeftp/) | يحدد أن [Uri](./) يتم الوصول إليه عبر بروتوكول نقل الملفات. |
| static [UriSchemeGopher](./urischemegopher/) | يحدد أن [Uri](./) يتم الوصول إليه عبر بروتوكول Gopher. |
| static [UriSchemeHttp](./urischemehttp/) | يحدد أن [Uri](./) يتم الوصول إليه عبر بروتوكول نقل النص الفائق. |
| static [UriSchemeHttps](./urischemehttps/) | يحدد أن [Uri](./) يتم الوصول إليه عبر بروتوكول نقل النص الفائق الآمن. |
| static [UriSchemeMailto](./urischememailto/) | يحدد أن [Uri](./) هو عنوان بريد إلكتروني ويتم الوصول إليه عبر بروتوكول نقل البريد البسيط. |
| static [UriSchemeNetPipe](./urischemenetpipe/) | يحدد أن [Uri](./) يتم الوصول إليه عبر مخطط NetPipe المستخدم من قبل [Windows](../../system.windows/) Communication Foundation. |
| static [UriSchemeNetTcp](./urischemenettcp/) | يحدد أن [Uri](./) يتم الوصول إليه عبر مخطط NetTcp المستخدم من قبل [Windows](../../system.windows/) Communication Foundation. |
| static [UriSchemeNews](./urischemenews/) | يحدد أن [Uri](./) هو مجموعة أخبار إنترنت ويتم الوصول إليه عبر بروتوكول نقل أخبار الشبكة. |
| static [UriSchemeNntp](./urischemenntp/) | يحدد أن [Uri](./) هو مجموعة أخبار إنترنت ويتم الوصول إليه عبر بروتوكول نقل أخبار الشبكة. |
## ملاحظات



```cpp
#include "system/smart_ptr.h"
#include "system/uri.h"
#include <iostream>

int main()
{
  const auto uri = System::MakeObject<System::Uri>(u"https://docs.codeporting.com/translator/cs2cpp/release-notes/2021/codeporting-translator-cs2cpp-21-9/");

std::cout <<
  "AbsolutePath: " << uri->get_AbsolutePath() << std::endl <<
  "AbsoluteUri: " << uri->get_AbsoluteUri() << std::endl <<
  "Authority: " << uri->get_Authority() << std::endl <<
  "DnsSafeHost: " << uri->get_DnsSafeHost() << std::endl <<
  "Fragment: " << uri->get_Fragment() << std::endl <<
  "Host: " << uri->get_Host() << std::endl <<
  "IdnHost: " << uri->get_IdnHost() << std::endl <<
  "LocalPath: " << uri->get_LocalPath() << std::endl <<
  "OriginalString: " << uri->get_OriginalString() << std::endl <<
  "PathAndQuery: " << uri->get_PathAndQuery() << std::endl <<
  "Port: " << uri->get_Port() << std::endl <<
  "Query: " << uri->get_Query() << std::endl <<
  "Scheme: " << uri->get_Scheme() << std::endl;

  return 0;
}
/*
This code example produces the following output:
AbsolutePath: /translator/cs2cpp/release-notes/2021/codeporting-translator-cs2cpp-21-9/
AbsoluteUri: https://docs.codeporting.com/translator/cs2cpp/release-notes/2021/codeporting-translator-cs2cpp-21-9/
Authority: docs.codeporting.com
DnsSafeHost: docs.codeporting.com
Fragment:
Host: docs.codeporting.com
IdnHost: docs.codeporting.com
LocalPath: /translator/cs2cpp/release-notes/2021/codeporting-translator-cs2cpp-21-9/
OriginalString: https://docs.codeporting.com/translator/cs2cpp/release-notes/2021/codeporting-translator-cs2cpp-21-9/
PathAndQuery: /translator/cs2cpp/release-notes/2021/codeporting-translator-cs2cpp-21-9/
Port: 443
Query:
Scheme: https
*/
```

## انظر أيضًا

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
