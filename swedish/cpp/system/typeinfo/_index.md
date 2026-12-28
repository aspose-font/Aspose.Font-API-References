---
title: "System::TypeInfo klass"
linktitle: "TypeInfo"
second_title: "Aspose.Font för C++"
description: "System::TypeInfo klass. Representerar en specifik typ och tillhandahåller information om den i C++."
type: docs
weight: 7500
url: /sv/cpp/system/typeinfo/
---
## TypeInfo class


Representerar en specifik typ och tillhandahåller information om den.

```cpp
class TypeInfo
```

## Nested classes

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AddAttribute](./addattribute/)(const ObjectPtr\&) | Lägger till det angivna attributet i listan över typens attribut. |
| [AddDefaultConstructor](./adddefaultconstructor/)() | Ställer in standardkonstruktör för typen T. |
| [AddDefaultConstructor](./adddefaultconstructor/)(DefaultConstructor) | Ställer in standardkonstruktör via funktorn som skapar klassinstansen. |
| [AddMember](./addmember/)(const SharedPtr\<System::Reflection::MemberInfo\>\&) | Lägger till den angivna medlemmen i listan över typens medlemmar. |
| [AddMethod](./addmethod/)(const SharedPtr\<System::Reflection::MethodInfo\>\&) | Lägger till en metod i listan över typens metoder. |
| static [BoxedValueType](./boxedvaluetype/)() | Tillhandahåller en unik [TypeInfo](./)-struktur för [BoxedValue](./boxedvalue/)-typen som kan delas av flera Boxed*-klasser. |
| [Equals](./equals/)(const TypeInfo\&) const |  |
| [Equals](./equals/)() const | Bestämmer om den aktuella typen är lika med den angivna typen. |
| [get_Assembly](./get_assembly/)() const | INTE IMPLEMENTERAD. Returnerar en pekare till den assembly där typen som representeras av det aktuella objektet är deklarerad. |
| [get_AssemblyQualifiedName](./get_assemblyqualifiedname/)() const | INTE IMPLEMENTERAD. Returnerar det fullständigt kvalificerade namnet inklusive assembly-namnet för typen som representeras av det aktuella objektet. |
| [get_BaseType](./get_basetype/)() const | Returnerar bastypens beskrivare. |
| [get_ContainsGenericParameters](./get_containsgenericparameters/)() const | Hämtar ett värde som indikerar om det aktuella Type-objektet har typparametrar som ännu inte har ersatts av specifika typer. |
| [get_DeclaredMember](./get_declaredmember/)(const String\&) const | Hämtar en lista över medlemmarna med angivet namn. |
| [get_FullName](./get_fullname/)() const | Returnerar det fullständigt kvalificerade namnet (men utan assembly-namnet) för typen som representeras av det aktuella objektet. |
| [get_GenericTypeArguments](./get_generictypearguments/)() const | Hämtar en array med de generiska typargumenten för denna typ. |
| [get_IsAbstract](./get_isabstract/)() const | Hämtar ett värde som indikerar om typen är abstrakt och måste överskuggas. |
| [get_IsArray](./get_isarray/)() const | Hämtar ett värde som indikerar om typen är en array. |
| [get_IsClass](./get_isclass/)() const | Hämtar ett värde som indikerar om typen är en klass eller en delegat; det vill säga, inte en värdetyp eller ett gränssnitt. |
| [get_IsEnum](./get_isenum/)() const | Hämtar ett värde som indikerar om den aktuella typen representerar en uppräkning. |
| [get_IsGenericType](./get_isgenerictype/)() const |  |
| [get_IsGenericTypeDefinition](./get_isgenerictypedefinition/)() const | Hämtar ett värde som indikerar om den aktuella typen representerar en generisk typdefinition, från vilken andra generiska typer kan konstrueras. |
| [get_IsInterface](./get_isinterface/)() const | Hämtar ett värde som indikerar om typen är ett gränssnitt; det vill säga, inte en klass eller en värdetyp. |
| [get_IsPublic](./get_ispublic/)() const | Hämtar ett värde som indikerar om typen är publik. |
| [get_IsSealed](./get_issealed/)() const | Hämtar ett värde som indikerar om typen är deklarerad sealed. |
| [get_IsValueType](./get_isvaluetype/)() const | Hämtar ett värde som indikerar om typen är en värdetyp. |
| [get_IsVisible](./get_isvisible/)() const | Hämtar ett värde som indikerar om typen kan nås av kod utanför assemblyn. |
| [get_Name](./get_name/)() const | Returnerar namnet på den typ som representeras av det aktuella objektet. |
| [get_Namespace](./get_namespace/)() const | Hämtar namnrymden för typen. |
| [GetConstructor](./getconstructor/)(const ArrayPtr\<TypeInfo\>\&) const | Söker efter en publik instanskonstruktor vars parametrar matchar typerna i den angivna arrayen. |
| [GetConstructors](./getconstructors/)(System::Reflection::BindingFlags) const | söker efter de konstruktorer som definierats för den aktuella typen, med hjälp av de angivna BindingFlags. |
| [GetConstructors](./getconstructors/)() const | Returnerar alla publika konstruktorer som definierats för den aktuella typen. |
| [GetCustomAttribute](./getcustomattribute/)(const TypeInfo\&) const | Söker efter det anpassade attributet av den angivna typen som har tillämpats på den typ som representeras av det aktuella objektet. |
| [GetCustomAttributes](./getcustomattributes/)() const | Returnerar en array som innehåller objekt som representerar alla anpassade attribut som tillämpas på typen. |
| [GetCustomAttributes](./getcustomattributes/)(const TypeInfo\&, bool) const | Returnerar en array som innehåller objekt som representerar specifika attribut som tillämpas på typen. |
| [GetElementType](./getelementtype/)() const | INTE IMPLEMENTERAD. |
| [GetField](./getfield/)(const System::String\&, System::Reflection::BindingFlags) const | Söker efter det angivna fältet med de angivna bindningsbegränsningarna. |
| [GetFields](./getfields/)(System::Reflection::BindingFlags) const | Söker efter fälten som definierats för den aktuella typen med de angivna bindningsbegränsningarna. |
| [GetGenericArguments](./getgenericarguments/)() const | Hämtar en array med de generiska typargumenten för denna typ. |
| [GetHashCode](./gethashcode/)() const | Returnerar en hashkod som är associerad med detta objekt. |
| [GetInterfaces](./getinterfaces/)() const | Hämtar alla gränssnitt som implementeras eller ärvs av den aktuella typen. |
| [GetMember](./getmember/)(const String\&) const | Hämtar en lista över medlemmarna med angivet namn. |
| [GetMethod](./getmethod/)(const String\&) const | Hämtar metod med angivet namn. |
| [GetMethods](./getmethods/)(System::Reflection::BindingFlags) const | Söker efter metoderna som definierats för den aktuella typen med de angivna bindningsbegränsningarna. |
| [GetMethods](./getmethods/)() const | Returnerar alla offentliga metoder för den aktuella typen. |
| [GetProperties](./getproperties/)() const | Returnerar alla offentliga egenskaper för den aktuella typen. |
| [GetProperties](./getproperties/)(System::Reflection::BindingFlags) const | Söker efter egenskaperna för den aktuella typen med de angivna bindningsbegränsningarna. |
| [GetTemplParamType](./gettemplparamtype/)() const | Hämtar mallparameter-typbeskrivaren. |
| [Hash](./hash/)() const | Returnerar ett hashvärde som är associerat med den typ som representeras av det aktuella objektet. |
| [IsAssignableFrom](./isassignablefrom/)(const TypeInfo\&) const | Avgör om en instans av en angiven typ kan tilldelas en variabel av den aktuella typen. |
| [IsDefined](./isdefined/)(const TypeInfo\&, bool) const | INTE IMPLEMENTERAD. Anger om ett eller flera attribut av den angivna typen eller dess avledda typer har tillämpats på denna medlem. |
| [IsInstanceOfType](./isinstanceoftype/)(const SharedPtr\<Object\>\&) const | Avgör om det angivna objektet är en instans av den aktuella typen. |
| [IsSubclassOf](./issubclassof/)(const TypeInfo\&) const | Avgör om typen som representeras av det aktuella objektet är en underklass till den angivna klassen. |
| [operator!=](./operator!=/)(const TypeInfo\&) const | Avgör om det aktuella och det angivna [TypeInfo](./)-objekten inte är lika. |
| [operator!=](./operator!=/)(std::nullptr_t) const | Avgör om det aktuella [TypeInfo](./)-objektet inte är ett null-objekt, d.v.s. det representerar någon typ. |
| [operator==](./operator==/)(const TypeInfo\&) const | Avgör om det aktuella och det angivna [TypeInfo](./)-objekten är lika. |
| [operator==](./operator==/)(std::nullptr_t) const | Avgör om det aktuella [TypeInfo](./)-objektet är ett null-objekt, d.v.s. det representerar ingen typ. |
| [reset](./reset/)() | Sätter [TypeInfo](./) till null. |
| [set_IsPublic](./set_ispublic/)(bool) | Sätter den offentliga flaggan. |
| [set_IsValueType](./set_isvaluetype/)(bool) | Sätter ett värde som indikerar om typen är en värdetyp. |
| [SetBaseType](./setbasetype/)(GetTypeInfoFunPtr) | Sätter basktypens beskrivare. |
| [SetTemplParamType](./settemplparamtype/)(const TypeInfo\&) | Ställer in mallparameter-typens beskrivare. |
| static [StringHash](./stringhash/)(const char_t *) | Beräknar hash för angiven sträng. |
| [ToString](./tostring/)() const | Returnerar en sträng som innehåller namnet på den typ som representeras av det aktuella objektet. |
| static [Type](./type/)() | Returnerar ett [TypeInfo](./)-objekt som representerar [TypeInfo](./)-klassen. |
| [TypeInfo](./typeinfo/)() | Standardkonstruktor (ingen typ är angiven). |
| [TypeInfo](./typeinfo/)(std::nullptr_t) | Null-objektkonstruktor (ingen typ är angiven). |
| [TypeInfo](./typeinfo/)(const char_t *) | Konstruktor. |
| [TypeInfo](./typeinfo/)(const char_t *, uint32_t) | Konstruktor. |
| [TypeInfo](./typeinfo/)(const std::type_info\&) | Konstruktor. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| static [EmptyType](./emptytype/) | Konstant som representerar en tom lista av [TypeInfo](./). |
| static [EmptyTypes](./emptytypes/) | Konstant som representerar en tom lista av [TypeInfo](./). |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [DefaultConstructor](./defaultconstructor/) | Funktionspekare för att konstruera typ. |
## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
