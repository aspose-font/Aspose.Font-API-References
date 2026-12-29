---
title: "System::Buffers::StandardFormat класс"
linktitle: "StandardFormat"
second_title: "Aspose.Font для C++"
description: "System::Buffers::StandardFormat класс. Представляет спецификатор стандартного формата с необязательной точностью. Он оборачивает символ формата (один символ, например ''D'', ''X'', ''O'' или ''\\\\0'' для формата по умолчанию) и необязательную точность в диапазоне [0, 99]. Этот тип следует выделять в стеке и передавать в функции по значению или по ссылке. Никогда не используйте класс System::SmartPtr для управления объектами этого типа в C++."
type: docs
weight: 1000
url: /ru/cpp/system.buffers/standardformat/
---
## StandardFormat class


Представляет спецификатор стандартного формата с необязательной точностью. Он оборачивает символ формата (один символ, например 'D', 'X', 'O' или '\\0' для формата по умолчанию) и необязательную точность в диапазоне [0, 99]. Этот тип следует выделять в стеке и передавать в функции по значению или по ссылке. Никогда не используйте класс [System::SmartPtr](../../system/smartptr/) для управления объектами этого типа.

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## Методы

| Метод | Описание |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | Определяет, равен ли текущий экземпляр указанному. |
| [get_Format](./get_format/)() const | Возвращает символ стандартного формата. |
| [get_IsDefault](./get_isdefault/)() const | Определяет, представляет ли этот экземпляр формат по умолчанию. |
| [get_Precision](./get_precision/)() const | Возвращает точность (количество цифр) для этого формата или NoPrecision, если её нет. |
| [GetHashCode](./gethashcode/)() const | Возвращает хеш-код для текущего [StandardFormat](./). |
| [StandardFormat](./standardformat/)() | Создаёт объект [StandardFormat](./) по умолчанию, представляющий формат по умолчанию. |
| explicit [StandardFormat](./standardformat/)(char_t) | Создаёт [StandardFormat](./) с указанным символом формата и без точности. |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | Создаёт [StandardFormat](./) с указанным символом формата и точностью. |
| [ToString](./tostring/)() const | Возвращает строковое представление текущего [StandardFormat](./). Экземпляры формата по умолчанию представлены как "default"; в остальных случаях представление состоит из символа формата, опционально за которым следует точность, например "X", "X4", "O". |
## Поля

| Поле | Описание |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | Символ, используемый для представления формата по умолчанию. Экземпляр, у которого свойство Format равно этому значению (и свойство Precision равно NoPrecision), считается форматом по умолчанию. |
| static constexpr [NoPrecision](./noprecision/) | Максимальное значение точности, которое можно указать. Точность, равная этому значению, означает «отсутствие явной точности». |
## См. также

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
