---
title: "فئة System::Xml::XmlTextReader"
linktitle: "XmlTextReader"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlTextReader class. يمثل القارئ الذي يوفر وصولًا سريعًا غير مخزن مؤقتًا وموجهًا للأمام إلى بيانات XML في C++."
type: docs
weight: 3900
url: /ar/cpp/system.xml/xmltextreader/
---
## XmlTextReader class


يمثل قارئًا يوفر وصولًا سريعًا، غير مخزن مؤقتًا، وموجهًا للأمام فقط إلى بيانات XML.

```cpp
class XmlTextReader : public System::Xml::XmlReader,
                      public System::Xml::IXmlLineInfo,
                      public System::Xml::IXmlNamespaceResolver
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Close](./close/)() override | يغيّر [XmlReader::get_ReadState](../xmlreader/get_readstate/) إلى **Closed**. |
| [get_AttributeCount](./get_attributecount/)() override | يرجع عنوان URI الأساسي للعقدة الحالية. |
| [get_BaseURI](./get_baseuri/)() override | يعيد عنوان URI الأساسي للعقدة الحالية. |
| [get_CanReadBinaryContent](./get_canreadbinarycontent/)() override | يرجع قيمة تشير إلى ما إذا كان [XmlTextReader](./) يطبق طرق قراءة المحتوى الثنائي. |
| [get_CanReadValueChunk](./get_canreadvaluechunk/)() override | يرجع قيمة تشير إلى ما إذا كان [XmlTextReader](./) يطبق طريقة [XmlReader::ReadValueChunk](../xmlreader/readvaluechunk/). |
| [get_CanResolveEntity](./get_canresolveentity/)() override | يعيد قيمة تشير إلى ما إذا كان هذا القارئ يستطيع تحليل الكيانات وحلها. |
| [get_Depth](./get_depth/)() override | يعيد عمق العقدة الحالية في مستند XML. |
| [get_DtdProcessing](./get_dtdprocessing/)() | يرجع تعداد [DtdProcessing](../dtdprocessing/). |
| [get_Encoding](./get_encoding/)() | يرجع ترميز المستند. |
| [get_EntityHandling](./get_entityhandling/)() | يرجع قيمة تحدد كيفية تعامل القارئ مع الكيانات. |
| [get_EOF](./get_eof/)() override | يعيد قيمة تشير إلى ما إذا كان القارئ في وضعية نهاية التدفق. |
| [get_HasValue](./get_hasvalue/)() override | يرجع قيمة تشير إلى ما إذا كان العقدة الحالية يمكن أن تحتوي على [XmlTextReader::get_Value](./get_value/) غير [String::Empty](../../system/string/empty/). |
| [get_IsDefault](./get_isdefault/)() override | يرجع قيمة تشير إلى ما إذا كانت العقدة الحالية سمة تم إنشاؤها من القيمة الافتراضية المعرفة في DTD أو المخطط. |
| [get_IsEmptyElement](./get_isemptyelement/)() override | يعيد قيمة تشير إلى ما إذا كانت العقدة الحالية عنصرًا فارغًا (على سبيل المثال، **<MyElement/>**). |
| [get_LineNumber](./get_linenumber/)() override | يرجع رقم السطر الحالي. |
| [get_LinePosition](./get_lineposition/)() override | يرجع موضع السطر الحالي. |
| [get_LocalName](./get_localname/)() override | يرجع الاسم المحلي للعقدة الحالية. |
| [get_Name](./get_name/)() override | يعيد الاسم المؤهل للعقدة الحالية. |
| [get_Namespaces](./get_namespaces/)() | يرجع قيمة تشير إلى ما إذا كان يجب دعم المساحات الاسمية. |
| [get_NamespaceURI](./get_namespaceuri/)() override | يعيد URI مساحة الاسم (كما هو معرف في مواصفة مساحة الاسم الخاصة بـ W3C) للعقدة التي يقع القارئ عليها. |
| [get_NameTable](./get_nametable/)() override | يعيد الـ [XmlNameTable](../xmlnametable/) المرتبط بهذا التنفيذ. |
| [get_NodeType](./get_nodetype/)() override | يرجع نوع العقدة الحالية. |
| [get_Normalization](./get_normalization/)() | يرجع قيمة تشير إلى ما إذا كان يجب تطبيع المسافات الفارغة وقيم السمات. |
| [get_Prefix](./get_prefix/)() override | يعيد بادئة مساحة الاسم المرتبطة بالعقدة الحالية. |
| [get_ProhibitDtd](./get_prohibitdtd/)() | يرجع قيمة تشير إلى ما إذا كان يجب السماح بمعالجة DTD. |
| [get_QuoteChar](./get_quotechar/)() override | يرجع حرف علامة الاقتباس المستخدم لإحاطة قيمة عقدة السمة. |
| [get_ReadState](./get_readstate/)() override | يعيد حالة القارئ. |
| [get_Value](./get_value/)() override | يعيد القيمة النصية للعقدة الحالية. |
| [get_WhitespaceHandling](./get_whitespacehandling/)() | يرجع قيمة تحدد كيفية معالجة المسافات الفارغة. |
| [get_XmlLang](./get_xmllang/)() override | يرجع نطاق **xml:lang** الحالي. |
| [get_XmlSpace](./get_xmlspace/)() override | يعيد نطاق **xml:space** الحالي. |
| [GetAttribute](./getattribute/)(String) override | يعيد قيمة السمة ذات الاسم المحدد. |
| [GetAttribute](./getattribute/)(String, String) override | يعيد قيمة السمة ذات الاسم المحلي المحدد وURI مساحة الاسم. |
| [GetAttribute](./getattribute/)(int32_t) override | يعيد قيمة السمة ذات الفهرس المحدد. |
| [GetNamespacesInScope](./getnamespacesinscope/)(XmlNamespaceScope) override | يرجع مجموعة تحتوي على جميع نطاقات الاسم الحالية في النطاق. |
| [GetRemainder](./getremainder/)() | يرجع باقي XML المخزن في الذاكرة المؤقتة. |
| [HasLineInfo](./haslineinfo/)() override | يرجع قيمة تشير إلى ما إذا كان الصنف يمكنه إرجاع معلومات السطر. |
| [LookupNamespace](./lookupnamespace/)(const String\&) override | يحلّ بادئة مساحة الاسم في نطاق العنصر الحالي. |
| [MoveToAttribute](./movetoattribute/)(String) override | ينتقل إلى السمة ذات الاسم المحدد. |
| [MoveToAttribute](./movetoattribute/)(String, String) override | ينتقل إلى السمة ذات الاسم المحلي المحدد وURI مساحة الاسم. |
| [MoveToAttribute](./movetoattribute/)(int32_t) override | ينتقل إلى السمة ذات الفهرس المحدد. |
| [MoveToElement](./movetoelement/)() override | ينتقل إلى العنصر الذي يحتوي على عقدة السمة الحالية. |
| [MoveToFirstAttribute](./movetofirstattribute/)() override | ينتقل إلى السمة الأولى. |
| [MoveToNextAttribute](./movetonextattribute/)() override | يتنقل إلى السمة التالية. |
| [Read](./read/)() override | يقرأ العقدة التالية من التدفق. |
| [ReadAttributeValue](./readattributevalue/)() override | يقوم بتحليل قيمة السمة إلى واحد أو أكثر من العقد **[Text](../../system.text/)**، **EntityReference**، أو **EndEntity**. |
| [ReadBase64](./readbase64/)(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) | يفك تشفير Base64 ويرجع البايتات الثنائية المفكوكة. |
| [ReadBinHex](./readbinhex/)(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) | يفك تشفير **BinHex** ويرجع البايتات الثنائية المفكوكة. |
| [ReadChars](./readchars/)(const ArrayPtr\<char16_t\>\&, int32_t, int32_t) | يقرأ محتويات النص لعنصر إلى مخزن مؤقت من الأحرف. تم تصميم هذه الطريقة لقراءة تدفقات نصية مدمجة كبيرة عن طريق استدعائها بشكل متتابع. |
| [ReadContentAsBase64](./readcontentasbase64/)(ArrayPtr\<uint8_t\>, int32_t, int32_t) override | يقرأ المحتوى ويرجع البايتات الثنائية المفكوكة **Base64**. |
| [ReadContentAsBinHex](./readcontentasbinhex/)(ArrayPtr\<uint8_t\>, int32_t, int32_t) override | يقرأ المحتوى ويرجع البايتات الثنائية المفكوكة **BinHex**. |
| [ReadElementContentAsBase64](./readelementcontentasbase64/)(ArrayPtr\<uint8_t\>, int32_t, int32_t) override | يقرأ العنصر ويقوم بفك تشفير محتوى Base64. |
| [ReadElementContentAsBinHex](./readelementcontentasbinhex/)(ArrayPtr\<uint8_t\>, int32_t, int32_t) override | يقرأ العنصر ويفك تشفير محتوى **BinHex**. |
| [ReadString](./readstring/)() override | يقرأ محتويات عنصر أو عقدة نصية كسلسلة. |
| [ResetState](./resetstate/)() | يعيد حالة القارئ إلى [ReadState::Initial](../readstate/). |
| [ResolveEntity](./resolveentity/)() override | يحل مرجع الكيان لعقد **EntityReference**. |
| [set_DtdProcessing](./set_dtdprocessing/)(System::Xml::DtdProcessing) | يضبط تعداد [DtdProcessing](../dtdprocessing/). |
| [set_EntityHandling](./set_entityhandling/)(System::Xml::EntityHandling) | يضبط قيمة تحدد كيفية تعامل القارئ مع الكيانات. |
| [set_Namespaces](./set_namespaces/)(bool) | يحدد قيمة تشير إلى ما إذا كان سيتم دعم النطاقات. |
| [set_Normalization](./set_normalization/)(bool) | يضبط قيمة تشير إلى ما إذا كان يجب تطبيع المسافات الفارغة وقيم السمات. |
| [set_ProhibitDtd](./set_prohibitdtd/)(bool) | يضبط قيمة تشير إلى ما إذا كان يجب السماح بمعالجة DTD. |
| [set_WhitespaceHandling](./set_whitespacehandling/)(System::Xml::WhitespaceHandling) | يضبط قيمة تحدد كيفية معالجة المسافات الفارغة. |
| [set_XmlResolver](./set_xmlresolver/)(const SharedPtr\<System::Xml::XmlResolver\>\&) | يضبط الـ [XmlResolver](../xmlresolver/) المستخدم لحل مراجع DTD. |
| [Skip](./skip/)() override | يتخطى أبناء العقدة الحالية. |
| [XmlTextReader](./xmltextreader/)(const SharedPtr\<IO::Stream\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام الدفق المحدد. |
| [XmlTextReader](./xmltextreader/)(const String\&, const SharedPtr\<IO::Stream\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام عنوان URL والدفق المحدد. |
| [XmlTextReader](./xmltextreader/)(const SharedPtr\<IO::Stream\>\&, const SharedPtr\<XmlNameTable\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام الدفق المحدد و[XmlNameTable](../xmlnametable/). |
| [XmlTextReader](./xmltextreader/)(const String\&, const SharedPtr\<IO::Stream\>\&, const SharedPtr\<XmlNameTable\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام عنوان URL والدفق و[XmlNameTable](../xmlnametable/). |
| [XmlTextReader](./xmltextreader/)(const SharedPtr\<IO::TextReader\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام الـ TextReader المحدد. |
| [XmlTextReader](./xmltextreader/)(const String\&, const SharedPtr\<IO::TextReader\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام عنوان URL والـ TextReader المحدد. |
| [XmlTextReader](./xmltextreader/)(const SharedPtr\<IO::TextReader\>\&, const SharedPtr\<XmlNameTable\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام الـ TextReader و[XmlNameTable](../xmlnametable/). |
| [XmlTextReader](./xmltextreader/)(const String\&, const SharedPtr\<IO::TextReader\>\&, const SharedPtr\<XmlNameTable\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام عنوان URL والـ TextReader و[XmlNameTable](../xmlnametable/). |
| [XmlTextReader](./xmltextreader/)(const SharedPtr\<IO::Stream\>\&, XmlNodeType, const SharedPtr\<XmlParserContext\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام الدفق، و[XmlNodeType](../xmlnodetype/)، و[XmlParserContext](../xmlparsercontext/). |
| [XmlTextReader](./xmltextreader/)(const String\&, XmlNodeType, const SharedPtr\<XmlParserContext\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام السلسلة، و[XmlNodeType](../xmlnodetype/)، و[XmlParserContext](../xmlparsercontext/). |
| [XmlTextReader](./xmltextreader/)(const String\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام الملف المحدد. |
| [XmlTextReader](./xmltextreader/)(const String\&, const SharedPtr\<XmlNameTable\>\&) | يُنشئ مثيلاً جديدًا من الفئة [XmlTextReader](./) باستخدام الملف المحدد و[XmlNameTable](../xmlnametable/). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى مثيل من هذه الفئة. |
## ملاحظات



يوصى باستخدام الفئة [XmlReader](../xmlreader/) بدلاً من ذلك.

يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء مثيلات من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

## انظر أيضًا

* Class [XmlReader](../xmlreader/)
* Class [IXmlLineInfo](../ixmllineinfo/)
* Class [IXmlNamespaceResolver](../ixmlnamespaceresolver/)
* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
