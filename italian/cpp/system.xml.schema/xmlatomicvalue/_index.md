---
title: "System::Xml::Schema::XmlAtomicValue classe"
linktitle: "XmlAtomicValue"
second_title: "Aspose.Font per C++"
description: "System::Xml::Schema::XmlAtomicValue classe. Rappresenta il valore tipizzato di un elemento XML convalidato o di un attributo. La classe XmlAtomicValue non può essere ereditata in C++."
type: docs
weight: 300
url: /it/cpp/system.xml.schema/xmlatomicvalue/
---
## XmlAtomicValue class


Rappresenta il valore tipizzato di un elemento XML convalidato o di un attributo. La classe [XmlAtomicValue](./) non può essere ereditata.

```cpp
class XmlAtomicValue : public System::Xml::XPath::XPathItem
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Clone](./clone/)() | Restituisce una copia di questo oggetto [XmlAtomicValue](./). |
| [get_IsNode](./get_isnode/)() override | Restituisce un valore che indica se l'elemento XML convalidato o l'attributo è un nodo [XPath](../../system.xml.xpath/) o un valore atomico. |
| [get_TypedValue](./get_typedvalue/)() override | Restituisce l'elemento XML convalidato o l'attributo corrente come oggetto boxed del tipo più appropriato secondo il suo tipo di schema. |
| [get_Value](./get_value/)() override | Restituisce il valore [String](../../system/string/) dell'elemento XML convalidato o dell'attributo. |
| [get_ValueAsBoolean](./get_valueasboolean/)() override | Restituisce il valore dell'elemento XML convalidato o dell'attributo come [Boolean](../../system/boolean/). |
| [get_ValueAsDateTime](./get_valueasdatetime/)() override | Restituisce il valore dell'elemento XML convalidato o dell'attributo come [DateTime](../../system/datetime/). |
| [get_ValueAsDouble](./get_valueasdouble/)() override | Restituisce il valore dell'elemento XML convalidato o dell'attributo come [Double](../../system/double/). |
| [get_ValueAsInt](./get_valueasint/)() override | Restituisce il valore dell'elemento XML convalidato o dell'attributo come [Int32](../../system/int32/). |
| [get_ValueAsLong](./get_valueaslong/)() override | Restituisce il valore dell'elemento XML convalidato o dell'attributo come [Int64](../../system/int64/). |
| [get_ValueType](./get_valuetype/)() override | Restituisce il tipo dell'elemento XML convalidato o dell'attributo. |
| [get_XmlType](./get_xmltype/)() override | Restituisce il [XmlSchemaType](../xmlschematype/) per l'elemento XML convalidato o l'attributo. |
| [ToString](./tostring/)() const override | Restituisce il valore [String](../../system/string/) dell'elemento XML convalidato o dell'attributo. |
| [ValueAs](./valueas/)(const TypeInfo\&, SharedPtr\<IXmlNamespaceResolver\>) override | Restituisce il valore dell'elemento XML convalidato o dell'attributo come il tipo specificato utilizzando l'oggetto [IXmlNamespaceResolver](../../system.xml/ixmlnamespaceresolver/) indicato per risolvere i prefissi di spazio dei nomi. |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [Ptr](./ptr/) | Un alias per un puntatore condiviso a un'istanza di questa classe. |
## Osservazioni



Gli oggetti di questa classe dovrebbero essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai istanze di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento.

## Vedi anche

* Class [XPathItem](../../system.xml.xpath/xpathitem/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
