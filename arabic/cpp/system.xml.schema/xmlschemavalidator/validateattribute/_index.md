---
title: "طريقة System::Xml::Schema::XmlSchemaValidator::ValidateAttribute method"
linktitle: "ValidateAttribute"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::Schema::XmlSchemaValidator::ValidateAttribute. تتحقق من اسم السمة، ومعرّف مساحة الاسم، والقيمة في سياق العنصر الحالي في C++."
type: docs
weight: 1600
url: /ar/cpp/system.xml.schema/xmlschemavalidator/validateattribute/
---
## XmlSchemaValidator::ValidateAttribute(const String\&, const String\&, const String\&, const SharedPtr\<XmlSchemaInfo\>\&) method


يتحقق من اسم السمة، وعنوان URI للمساحة الاسمية، والقيمة في سياق العنصر الحالي.

```cpp
SharedPtr<Object> System::Xml::Schema::XmlSchemaValidator::ValidateAttribute(const String &localName, const String &namespaceUri, const String &attributeValue, const SharedPtr<XmlSchemaInfo> &schemaInfo)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| localName | const String\& | الاسم المحلي للسمة التي سيتم التحقق منها. |
| namespaceUri | const String\& | معرّف مساحة الاسم للسمة التي سيتم التحقق منها. |
| attributeValue | const String\& | قيمة السمة التي سيتم التحقق منها. |
| schemaInfo | const SharedPtr\<XmlSchemaInfo\>\& | كائن [XmlSchemaInfo](../../xmlschemainfo/) تُعيّن خصائصه عند نجاح التحقق من السمة. يمكن أن يكون هذا المعامل **nullptr**. |

### ReturnValue

قيمة السمة التي تم التحقق منها.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [XmlSchemaInfo](../../xmlschemainfo/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaValidator::ValidateAttribute(const String\&, const String\&, XmlValueGetter, const SharedPtr\<XmlSchemaInfo\>\&) method


يتحقق من اسم السمة، وعنوان URI للمساحة الاسمية، والقيمة في سياق العنصر الحالي.

```cpp
SharedPtr<Object> System::Xml::Schema::XmlSchemaValidator::ValidateAttribute(const String &localName, const String &namespaceUri, XmlValueGetter attributeValue, const SharedPtr<XmlSchemaInfo> &schemaInfo)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| localName | const String\& | الاسم المحلي للسمة التي سيتم التحقق منها. |
| namespaceUri | const String\& | معرّف مساحة الاسم للسمة التي سيتم التحقق منها. |
| attributeValue | XmlValueGetter | استدعاء [XmlValueGetter](../../xmlvaluegetter/) يُستخدم لتمرير قيمة السمة كنوع متوافق مع نوع تعريف لغة مخطط XML [Schema](../../) (XSD) للسمة. |
| schemaInfo | const SharedPtr\<XmlSchemaInfo\>\& | كائن [XmlSchemaInfo](../../xmlschemainfo/) تُعيّن خصائصه عند نجاح التحقق من السمة. هذا المعامل ويمكن أن يكون **nullptr**. |

### ReturnValue

قيمة السمة التي تم التحقق منها.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Typedef [XmlValueGetter](../../xmlvaluegetter/)
* Class [XmlSchemaInfo](../../xmlschemainfo/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
