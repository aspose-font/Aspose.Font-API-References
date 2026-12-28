---
title: "Класс TtfNameTable"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.TtfTables.TtfNameTable. Представляет таблицу имён файла шрифта TTF"
type: docs
weight: 1220
url: /ru/net/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class

Представляет таблицу "name" файла шрифта TTF.

```csharp
public class TtfNameTable : TtfTableBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Получает смещение от начала sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Ссылка на репозиторий таблиц TTF. |
| static [Tag](../../aspose.font.ttftables/ttfnametable/tag/) { get; } | Получает тег таблицы. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddMultiLanguageNames](../../aspose.font.ttftables/ttfnametable/addmultilanguagenames/)(MultiLanguageString, PlatformId, ushort, NameId) | Извлекает все многоязычные строки из переданного объекта *mlNames* и создает соответствующую структуру NameRecord для каждой извлечённой строки, используя переданные параметры *platformId*, *platformSpecificId* и *nameId*. Значение поля languageID извлекается из объекта *mlNames*. Только что созданная запись добавляется в таблицу. Если будет найдена запись, совпадающая с только что созданной по полям platformID, platformSpecificID, nameID и languageId, то новая запись не будет добавлена, а данные строки будут обновлены в существующей записи. |
| [AddName](../../aspose.font.ttftables/ttfnametable/addname/)(NameId, PlatformId, int, int, string) | Добавляет запись в таблицу. Категория строковых данных, которую следует добавить, указывается параметром *name*. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords)(PlatformId, ushort) | Удаляет все записи, связанные с указанной платформой |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_1)(PlatformId, ushort, NameId) | Удаляет все записи, связанные с переданными параметрами |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_2)(PlatformId, ushort, NameId, ushort) | Удаляет запись(и), связанные с указанными параметрами |
| [DeleteRecordsByNameId](../../aspose.font.ttftables/ttfnametable/deleterecordsbynameid/)(NameId) | Удаляет все записи, связанные с переданным параметром nameId |
| [GetAllNameRecords](../../aspose.font.ttftables/ttfnametable/getallnamerecords/)() | Возвращает все структуры [`NameRecord`](../ttfnametable.namerecord/) из таблицы |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid)(NameId) | Возвращает имя по nameId. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_1)(NameId, PlatformId) | Возвращает имя по nameId, используя переданный идентификатор платформы. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_2)(NameId, PlatformId, ushort) | Возвращает имя в виде объекта типа [`MultiLanguageString`](../../aspose.font/multilanguagestring/). Метод собирает все структуры NameRecord, совпадающие с переданными параметрами nameId, platformId и platformSpecificId, а затем создает результирующий объект на основе этого списка структур. |
| [GetNameById](../../aspose.font.ttftables/ttfnametable/getnamebyid/)(NameId) | Возвращает имя по nameId, если найдено, иначе null |
| [GetNameRecordsByNameId](../../aspose.font.ttftables/ttfnametable/getnamerecordsbynameid/)(NameId) | Возвращает все структуры [`NameRecord`](../ttfnametable.namerecord/), у которых поле NameId равно переданному значению *nameId*. Если записи не найдены, будет возвращён пустой массив. |
| [UpdateName](../../aspose.font.ttftables/ttfnametable/updatename/)(PlatformId, ushort, NameId, ushort, string) | Обновляет имя в записи(ях), связанных с указанной платформой (комбинация platformId и platformSpecificId), категорией (nameId) и языком (languageId). |
| [UpdateNamesByNameId](../../aspose.font.ttftables/ttfnametable/updatenamesbynameid/)(NameId, string) | Выбирает все записи, связанные с логической строковой категорией, указанной параметром nameId, и обновляет поле name (строковые данные) в этих записях. Поля, связанные с платформой (platformID, Platform-specific encoding ID) и языком (Language ID), этим методом не затрагиваются. Заменяются только строковые данные имени на новое имя. Используйте этот метод с осторожностью, так как он заменит оригинальные имена для всех платформ и языков, связанных с nameId. Это может вызвать конфликты в случаях, когда оригинальные имена имели разные значения, поскольку операция замены меняет все эти значения на одно новое. И новое значение может быть логически несовместимо с некоторыми платформами и языками. Метод полезен в ситуациях, когда оригинальное имя имеет единственное представление для всех платформ и языков, например, когда строковые данные имени находятся в английском языке. |

## Другие члены

| Имя | Описание |
| --- | --- |
| enum [MacLanguageId](../../aspose.font.ttftables/ttfnametable.maclanguageid) | Перечисление идентификаторов языков платформы Macintosh. |
| enum [MacPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.macplatformspecificid) | Представляет перечисление PlatformSpecificId для платформы Macintosh. |
| enum [MSLanguageId](../../aspose.font.ttftables/ttfnametable.mslanguageid) | Перечисление идентификаторов языков платформы Microsoft. |
| enum [MSPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.msplatformspecificid) | Представляет перечисление PlatformSpecificId Microsoft платформы. |
| enum [NameId](../../aspose.font.ttftables/ttfnametable.nameid) | Представляет NameId. |
| class [NameRecord](../../aspose.font.ttftables/ttfnametable.namerecord) | Представляет структуру NameRecord таблицы 'name' |
| enum [PlatformId](../../aspose.font.ttftables/ttfnametable.platformid) | Представляет перечисление PlatformId. |
| enum [UnicodePlatformSpecificId](../../aspose.font.ttftables/ttfnametable.unicodeplatformspecificid) | Представляет Unicode‑специфичное для платформы перечисление. |

### См. также

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


