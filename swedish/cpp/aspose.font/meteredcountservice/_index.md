---
title: "Aspose::Font::MeteredCountService klass"
linktitle: "MeteredCountService"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::MeteredCountService klass. Denna interna klass används för att hantera kundens konsumtionsdata, enheten är MB i C++."
type: docs
weight: 2700
url: /sv/cpp/aspose.font/meteredcountservice/
---
## MeteredCountService class


Denna interna klass används för att hantera kundens konsumtionsdata, enheten är MB.

```cpp
class MeteredCountService : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [_IncreaseCount](./_increasecount/)(System::Decimal, bool) |  |
| [_IncreaseCredit](./_increasecredit/)(int64_t, bool) |  |
| [Flush](./flush/)() |  |
| static [get_Instance](./get_instance/)() |  |
| [GetAndResetCount](./getandresetcount/)() | Hämtar och återställer kundens konsumtionsfilstorlek. |
| [GetAndResetCredit](./getandresetcredit/)() | Hämta och återställ kundens konsumtionskredit. |
| [IncreaseCount](./increasecount/)(double) | Öka kundens konsumtionsfilstorlek och försök ladda upp data. |
| [IncreaseCount](./increasecount/)(System::Decimal, bool) | Öka kundens konsumtionsfilstorlek. |
| [IncreaseCredit](./increasecredit/)(int64_t) | Öka kundens konsumtionskredit och försök ladda upp. |
| [IncreaseCredit](./increasecredit/)(int64_t, bool) | Öka kundens konsumtionskredit. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| [LastServerInternalErrorTime](./lastserverinternalerrortime/) |  |
| [LastUploadFailTime](./lastuploadfailtime/) |  |
| static [MAX_SERVER_INTERNAL_ERROR_TIME_INTERVAL](./max_server_internal_error_time_interval/) |  |
| static [MAX_UPLOAD_FAIL_RESET_NUMBER](./max_upload_fail_reset_number/) |  |
| static [MAX_UPLOAD_FAIL_RESET_TIME_INTERVAL](./max_upload_fail_reset_time_interval/) |  |
| [ServerInternalErrorLock](./serverinternalerrorlock/) |  |
| [UploadFailLock](./uploadfaillock/) |  |
| [UploadFailNumber](./uploadfailnumber/) |  |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
