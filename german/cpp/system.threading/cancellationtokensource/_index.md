---
title: "System::Threading::CancellationTokenSource Klasse"
linktitle: "CancellationTokenSource"
second_title: "Aspose.Font für C++"
description: "System::Threading::CancellationTokenSource Klasse. Eine Abbruch-Token-Quelle, die verwendet werden kann, um Abbruchbenachrichtigungen in C++ auszulösen."
type: docs
weight: 500
url: /de/cpp/system.threading/cancellationtokensource/
---
## CancellationTokenSource class


Eine Abbruch-Token-Quelle, die verwendet werden kann, um Abbruchbenachrichtigungen auszulösen.

```cpp
class CancellationTokenSource : public System::IDisposable
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Cancel](./cancel/)() | Kommuniziert eine Anforderung zum Abbruch. |
| [CancellationTokenSource](./cancellationtokensource/)() | Konstruiert eine neue [CancellationTokenSource](./). |
| static [CreateLinkedTokenSource](./createlinkedtokensource/)(const CancellationToken\&, const CancellationToken\&) | Erstellt eine verknüpfte Token-Quelle, die abbricht, wenn einer der bereitgestellten Tokens abbricht. |
| [Dispose](./dispose/)() override | Gibt alle von der [CancellationTokenSource](./) genutzten Ressourcen frei. |
| [get_IsCancellationRequested](./get_iscancellationrequested/)() const | Ermittelt, ob ein Abbruch angefordert wurde. |
| [get_Token](./get_token/)() const | Ermittelt das mit dieser Quelle verbundene Abbruch-Token. |
## Hinweise


Stellt Mechanismen zum Erzeugen und Steuern von Abbruch-Token für kooperative Abbrüche von Vorgängen bereit.
## Siehe auch

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
