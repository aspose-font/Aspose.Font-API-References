---
title: "Aspose.Font.CffDataProviders"
second_title: "Справочник API Aspose.Font для .NET"
description: "Пространство имен Aspose.Font.CffDataProviders предоставляет классы, используемые для получения и обновления данных из различных структур CFF."
type: docs
weight: 30
url: /ru/net/aspose.font.cffdataproviders/
---
Пространство имён **Aspose.Font.CffDataProviders** предоставляет классы, используемые для получения и обновления данных из различных структур CFF.

## Классы

| Класс | Описание |
| --- | --- |
| [NameIndexDataProvider](./nameindexdataprovider/) | Объявляет функциональность доступа к структуре CFF Name INDEX. |
| [PrivateDictDataProvider](./privatedictdataprovider/) | Объявляет функциональность чтения/обновления структуры CFF Private DICT. |
| [StringIndexDataProvider](./stringindexdataprovider/) | Объявляет функциональность доступа к структуре CFF String INDEX. |
| [TopDictDataProvider](./topdictdataprovider/) | Объявляет функциональность чтения/обновления структуры CFF Top DICT. |
## Интерфейсы

| Интерфейс | Описание |
| --- | --- |
| [ICffIndexDataProvider](./icffindexdataprovider/) | Базовый интерфейс для доступа к структурам INDEX шрифтов CFF. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [CffIndexProviderType](./cffindexprovidertype/) | Указывает структуры INDEX, поддерживаемые семейством интерфейсов поставщика индексов. |
| [CffUpdateStringIndexStrategy](./cffupdatestringindexstrategy/) | Указывает, как добавлять строки в хранилище CFF String INDEX. При попытке добавить строку в CFF String INDEX может возникнуть ситуация, когда эта строка уже присутствует в String INDEX. Используя параметр SearchForDuplicates, можно принудительно выполнить поиск по String INDEX, чтобы определить, присутствует ли строка уже. Такой подход экономит место в структуре String INDEX, но требует больше времени для добавления строки. |


