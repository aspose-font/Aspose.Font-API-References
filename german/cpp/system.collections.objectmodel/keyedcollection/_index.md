---
title: "System::Collections::ObjectModel::KeyedCollection class"
linktitle: "KeyedCollection"
second_title: "Aspose.Font für C++"
description: "System::Collections::ObjectModel::KeyedCollection class. Abstrakte Sammlung von Elementen mit eingebetteten Schlüsseln. Objekte dieser Klasse sollten nur mit der Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion‑Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben in C++."
type: docs
weight: 200
url: /de/cpp/system.collections.objectmodel/keyedcollection/
---
## KeyedCollection class


Abstrakte Sammlung von Elementen mit eingebetteten Schlüsseln. Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion‑Fehlern führt. Wickeln Sie diese Klasse immer in den [System::SmartPtr](../../system/smartptr/)‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
template<typename TKey,typename TItem>class KeyedCollection : public System::Collections::ObjectModel::Collection<TItem>
```


| Parameter | Beschreibung |
| --- | --- |
| TKey | Schlüsseltyp. |
| TItem | Wertetyp. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Add](./add/)(const TItem\&) override | Element am Ende des Containers hinzufügen. |
| [Contains](./contains/)(TKey) | Überprüft, ob der Schlüssel im Container vorhanden ist. |
| [get_Comparer](./get_comparer/)() | Ermittelt den Vergleichsoperator. |
| [idx_get](./idx_get/)(TKey) | Ruft das Element an einem bestimmten Index ab. |
| [Remove](./remove/)(TKey) | Entfernt den Schlüssel aus dem Container. |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Bewirkt, dass ein bestimmtes Template-Argument als schwacher Zeiger statt als gemeinsamer Zeiger behandelt wird (falls zutreffend). |
## Felder

| Feld | Beschreibung |
| --- | --- |
| [comparer](./comparer/) | Zu verwendender Vergleichsoperator. |
| static [defaultThreshold](./defaultthreshold/) | Schwellenwert für die Erstellung des Lookup-Wörterbuchs, Standard. |
| [dict](./dict/) | Gekapseltes Wörterbuch. |
| [keyCount](./keycount/) | Anzahl der in die Sammlung eingefügten Schlüssel. |
| [threshold](./threshold/) | Schwellenwert für die Erstellung des Lookup-Wörterbuchs, lokal. |

## Siehe auch

* Class [Collection](../collection/)
* Namespace [System::Collections::ObjectModel](../)
* Library [Aspose.Font for C++](../../)
