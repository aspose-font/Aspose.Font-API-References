---
title: "Класс Aspose::Font::MeteredCountService"
linktitle: "MeteredCountService"
second_title: "Aspose.Font для C++"
description: "Класс Aspose::Font::MeteredCountService. Этот внутренний класс используется для обработки данных потребления клиента, единица измерения — МБ, в C++."
type: docs
weight: 2700
url: /ru/cpp/aspose.font/meteredcountservice/
---
## MeteredCountService class


Этот внутренний класс используется для обработки данных о потреблении клиента, единица измерения — МБ.

```cpp
class MeteredCountService : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [_IncreaseCount](./_increasecount/)(System::Decimal, bool) |  |
| [_IncreaseCredit](./_increasecredit/)(int64_t, bool) |  |
| [Flush](./flush/)() |  |
| static [get_Instance](./get_instance/)() |  |
| [GetAndResetCount](./getandresetcount/)() | Получает и сбрасывает размер файла потребления клиента. |
| [GetAndResetCredit](./getandresetcredit/)() | Получает и сбрасывает кредит потребления клиента. |
| [IncreaseCount](./increasecount/)(double) | Увеличивает размер файла потребления клиента и пытается загрузить данные. |
| [IncreaseCount](./increasecount/)(System::Decimal, bool) | Увеличивает размер файла потребления клиента. |
| [IncreaseCredit](./increasecredit/)(int64_t) | Увеличивает кредит потребления клиента и пытается загрузить. |
| [IncreaseCredit](./increasecredit/)(int64_t, bool) | Увеличивает кредит потребления клиента. |
## Поля

| Поле | Описание |
| --- | --- |
| [LastServerInternalErrorTime](./lastserverinternalerrortime/) |  |
| [LastUploadFailTime](./lastuploadfailtime/) |  |
| static [MAX_SERVER_INTERNAL_ERROR_TIME_INTERVAL](./max_server_internal_error_time_interval/) |  |
| static [MAX_UPLOAD_FAIL_RESET_NUMBER](./max_upload_fail_reset_number/) |  |
| static [MAX_UPLOAD_FAIL_RESET_TIME_INTERVAL](./max_upload_fail_reset_time_interval/) |  |
| [ServerInternalErrorLock](./serverinternalerrorlock/) |  |
| [UploadFailLock](./uploadfaillock/) |  |
| [UploadFailNumber](./uploadfailnumber/) |  |
## См. также

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
