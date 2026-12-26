---
title: "Класс System::TypeInfo"
linktitle: "TypeInfo"
second_title: "Aspose.Font для C++"
description: "Класс System::TypeInfo. Представляет конкретный тип и предоставляет информацию о нём в C++."
type: docs
weight: 7500
url: /ru/cpp/system/typeinfo/
---
## TypeInfo class


Представляет конкретный тип и предоставляет информацию о нём.

```cpp
class TypeInfo
```

## Nested classes

## Методы

| Метод | Описание |
| --- | --- |
| [AddAttribute](./addattribute/)(const ObjectPtr\&) | Добавляет указанный атрибут в список атрибутов типа. |
| [AddDefaultConstructor](./adddefaultconstructor/)() | Устанавливает конструктор по умолчанию для типа T. |
| [AddDefaultConstructor](./adddefaultconstructor/)(DefaultConstructor) | Устанавливает конструктор по умолчанию с помощью функторa, который создает экземпляр класса. |
| [AddMember](./addmember/)(const SharedPtr\<System::Reflection::MemberInfo\>\&) | Добавляет указанный член в список членов типа. |
| [AddMethod](./addmethod/)(const SharedPtr\<System::Reflection::MethodInfo\>\&) | Добавляет метод в список методов типа. |
| static [BoxedValueType](./boxedvaluetype/)() | Предоставляет уникальную структуру [TypeInfo](./) для типа [BoxedValue](./boxedvalue/), которой могут пользоваться несколько классов Boxed*. |
| [Equals](./equals/)(const TypeInfo\&) const |  |
| [Equals](./equals/)() const | Определяет, равен ли текущий тип указанному типу. |
| [get_Assembly](./get_assembly/)() const | НЕ РЕАЛИЗОВАНО. Возвращает указатель на сборку, в которой объявлен тип, представленный текущим объектом. |
| [get_AssemblyQualifiedName](./get_assemblyqualifiedname/)() const | НЕ РЕАЛИЗОВАНО. Возвращает полностью квалифицированное имя, включая имя сборки, типа, представленного текущим объектом. |
| [get_BaseType](./get_basetype/)() const | Возвращает дескриптор базового типа. |
| [get_ContainsGenericParameters](./get_containsgenericparameters/)() const | Возвращает значение, указывающее, имеет ли текущий объект Type параметры типа, которые не заменены конкретными типами. |
| [get_DeclaredMember](./get_declaredmember/)(const String\&) const | Получает список членов с указанным именем. |
| [get_FullName](./get_fullname/)() const | Возвращает полностью квалифицированное имя (без имени сборки) типа, представленного текущим объектом. |
| [get_GenericTypeArguments](./get_generictypearguments/)() const | Получает массив аргументов обобщённого типа для этого типа. |
| [get_IsAbstract](./get_isabstract/)() const | Возвращает значение, указывающее, является ли тип абстрактным и требует переопределения. |
| [get_IsArray](./get_isarray/)() const | Возвращает значение, указывающее, является ли тип массивом. |
| [get_IsClass](./get_isclass/)() const | Возвращает значение, указывающее, является ли тип классом или делегатом; то есть не типом-значением и не интерфейсом. |
| [get_IsEnum](./get_isenum/)() const | Возвращает значение, указывающее, представляет ли текущий тип перечисление. |
| [get_IsGenericType](./get_isgenerictype/)() const |  |
| [get_IsGenericTypeDefinition](./get_isgenerictypedefinition/)() const | Возвращает значение, указывающее, представляет ли текущий тип определение обобщённого типа, из которого могут быть построены другие обобщённые типы. |
| [get_IsInterface](./get_isinterface/)() const | Возвращает значение, указывающее, является ли тип интерфейсом; то есть не классом и не типом-значением. |
| [get_IsPublic](./get_ispublic/)() const | Возвращает значение, указывающее, является ли тип публичным. |
| [get_IsSealed](./get_issealed/)() const | Возвращает значение, указывающее, объявлен ли тип как sealed. |
| [get_IsValueType](./get_isvaluetype/)() const | Возвращает значение, указывающее, является ли тип типом значения. |
| [get_IsVisible](./get_isvisible/)() const | Возвращает значение, указывающее, может ли тип быть доступен коду за пределами сборки. |
| [get_Name](./get_name/)() const | Возвращает имя типа, представленного текущим объектом. |
| [get_Namespace](./get_namespace/)() const | Возвращает пространство имён типа. |
| [GetConstructor](./getconstructor/)(const ArrayPtr\<TypeInfo\>\&) const | Ищет публичный конструктор экземпляра, параметры которого соответствуют типам в указанном массиве. |
| [GetConstructors](./getconstructors/)(System::Reflection::BindingFlags) const | Ищет конструкторы, определённые для текущего типа, используя указанные BindingFlags. |
| [GetConstructors](./getconstructors/)() const | Возвращает все публичные конструкторы, определённые для текущего типа. |
| [GetCustomAttribute](./getcustomattribute/)(const TypeInfo\&) const | Ищет пользовательский атрибут указанного типа, применённый к типу, представленному текущим объектом. |
| [GetCustomAttributes](./getcustomattributes/)() const | Возвращает массив, содержащий объекты, представляющие все пользовательские атрибуты, применённые к типу. |
| [GetCustomAttributes](./getcustomattributes/)(const TypeInfo\&, bool) const | Возвращает массив, содержащий объекты, представляющие конкретные атрибуты, применённые к типу. |
| [GetElementType](./getelementtype/)() const | НЕ РЕАЛИЗОВАНО. |
| [GetField](./getfield/)(const System::String\&, System::Reflection::BindingFlags) const | Ищет указанное поле, используя указанные ограничения привязки. |
| [GetFields](./getfields/)(System::Reflection::BindingFlags) const | Ищет поля, определённые для текущего типа, используя указанные ограничения привязки. |
| [GetGenericArguments](./getgenericarguments/)() const | Получает массив аргументов обобщённого типа для этого типа. |
| [GetHashCode](./gethashcode/)() const | Возвращает хеш‑код, связанный с этим экземпляром. |
| [GetInterfaces](./getinterfaces/)() const | Возвращает все интерфейсы, реализованные или унаследованные текущим типом. |
| [GetMember](./getmember/)(const String\&) const | Получает список членов с указанным именем. |
| [GetMethod](./getmethod/)(const String\&) const | Возвращает метод с указанным именем. |
| [GetMethods](./getmethods/)(System::Reflection::BindingFlags) const | Ищет методы, определённые для текущего типа, используя указанные ограничения привязки. |
| [GetMethods](./getmethods/)() const | Возвращает все публичные методы текущего типа. |
| [GetProperties](./getproperties/)() const | Возвращает все публичные свойства текущего типа. |
| [GetProperties](./getproperties/)(System::Reflection::BindingFlags) const | Ищет свойства текущего типа, используя указанные ограничения привязки. |
| [GetTemplParamType](./gettemplparamtype/)() const | Возвращает дескриптор типа параметра шаблона. |
| [Hash](./hash/)() const | Возвращает хеш‑значение, связанное с типом, представленным текущим объектом. |
| [IsAssignableFrom](./isassignablefrom/)(const TypeInfo\&) const | Определяет, может ли экземпляр указанного типа быть присвоен переменной текущего типа. |
| [IsDefined](./isdefined/)(const TypeInfo\&, bool) const | НЕ РЕАЛИЗОВАНО. Указывает, применён ли один или несколько атрибутов указанного типа или его производных к этому члену. |
| [IsInstanceOfType](./isinstanceoftype/)(const SharedPtr\<Object\>\&) const | Определяет, является ли указанный объект экземпляром текущего типа. |
| [IsSubclassOf](./issubclassof/)(const TypeInfo\&) const | Определяет, является ли тип, представленный текущим объектом, подклассом указанного класса. |
| [operator!=](./operator!=/)(const TypeInfo\&) const | Определяет, не равны ли текущий и указанный объекты [TypeInfo](./). |
| [operator!=](./operator!=/)(std::nullptr_t) const | Определяет, не является ли текущий объект [TypeInfo](./) нулевым объектом, т.д. представляет какой-либо тип. |
| [operator==](./operator==/)(const TypeInfo\&) const | Определяет, равны ли текущий и указанный объекты [TypeInfo](./). |
| [operator==](./operator==/)(std::nullptr_t) const | Определяет, является ли текущий объект [TypeInfo](./) нулевым объектом, т.д. не представляет никакого типа. |
| [reset](./reset/)() | Устанавливает [TypeInfo](./) в null. |
| [set_IsPublic](./set_ispublic/)(bool) | Устанавливает флаг public. |
| [set_IsValueType](./set_isvaluetype/)(bool) | Устанавливает значение, указывающее, является ли тип типом-значением. |
| [SetBaseType](./setbasetype/)(GetTypeInfoFunPtr) | Устанавливает дескриптор базового типа. |
| [SetTemplParamType](./settemplparamtype/)(const TypeInfo\&) | Устанавливает дескриптор типа параметра шаблона. |
| static [StringHash](./stringhash/)(const char_t *) | Вычисляет хеш для указанной строки. |
| [ToString](./tostring/)() const | Возвращает строку, содержащую имя типа, представленного текущим объектом. |
| static [Type](./type/)() | Возвращает объект [TypeInfo](./), представляющий класс [TypeInfo](./). |
| [TypeInfo](./typeinfo/)() | Конструктор по умолчанию (тип не установлен). |
| [TypeInfo](./typeinfo/)(std::nullptr_t) | Конструктор нулевого объекта (тип не установлен). |
| [TypeInfo](./typeinfo/)(const char_t *) | Конструктор. |
| [TypeInfo](./typeinfo/)(const char_t *, uint32_t) | Конструктор. |
| [TypeInfo](./typeinfo/)(const std::type_info\&) | Конструктор. |
## Поля

| Поле | Описание |
| --- | --- |
| static [EmptyType](./emptytype/) | Константа, представляющая пустой список [TypeInfo](./). |
| static [EmptyTypes](./emptytypes/) | Константа, представляющая пустой список [TypeInfo](./). |
## Typedefs

| Типовое определение | Описание |
| --- | --- |
| [DefaultConstructor](./defaultconstructor/) | Указатель на функцию для создания типа. |
## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
