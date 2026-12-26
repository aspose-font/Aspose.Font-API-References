---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::connect метод"
linktitle: "соединить"
second_title: "Aspose.Font для C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::connect метод. Добавляет указанный делегат в коллекцию в C++."
type: docs
weight: 400
url: /ru/cpp/system/multicastdelegate_returntype(argumenttypes...)_/connect/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(Callback) method


Добавляет указанный делегат в коллекцию.

```cpp
MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(Callback callback)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| обратный вызов | Callback | Делегат, который нужно добавить в коллекцию |

### ReturnValue

Ссылка на себя

## См. также

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*, ClassType *) method


Добавляет указанный нестатический метод указанного объекта в коллекцию делегатов.

```cpp
template<class MemberType,class ClassType> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*member, ClassType *obj)
```


| Параметр | Описание |
| --- | --- |
| MemberType | Тип нестатического метода, который будет добавлен в коллекцию делегатов |
| ClassType | Тип метода объекта, который будет добавлен в делегат |

| Параметр | Тип | Описание |
| --- | --- | --- |
| член | MemberType ClassType::* | Указатель на нестатический метод указанного объекта |
| obj | ClassType * | Указатель на метод члена объекта, который будет добавлен в коллекцию делегатов |

### ReturnValue

Ссылка на себя

## См. также

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*, const SharedPtr\<ClassType\>\&) method


Добавляет указанный нестатический метод указанного объекта в коллекцию делегатов.

```cpp
template<class MemberType,class ClassType> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*member, const SharedPtr<ClassType> &obj)
```


| Параметр | Описание |
| --- | --- |
| MemberType | Тип нестатического метода, который будет добавлен в коллекцию делегатов |
| ClassType | Тип метода объекта, который будет добавлен в коллекцию делегатов |

| Параметр | Тип | Описание |
| --- | --- | --- |
| член | MemberType ClassType::* | Указатель на нестатический метод указанного объекта |
| obj | const SharedPtr\<ClassType\>\& | Разделяемый указатель на метод члена объекта, который будет добавлен в коллекцию делегатов |

### ReturnValue

Ссылка на себя

## См. также

* Typedef [SharedPtr](../../sharedptr/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MulticastDelegate\&) method


Добавляет указанный объект MulticastDelegate в коллекцию делегатов.

```cpp
MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MulticastDelegate &other)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | MulticastDelegate\& | Экземпляр класса MulticastDelegate для добавления в коллекцию делегатов |

### ReturnValue

Ссылка на себя

## См. также

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(std::function\<R(Args...)>) method


Добавляет указанный объект функции в коллекцию делегатов. Объект функции преобразуется в тип делегата [Callback](../callback/) перед добавлением в коллекцию.

```cpp
template<class R,class...> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(std::function<R(Args...)> f)
```


| Параметр | Описание |
| --- | --- |
| R | Тип возвращаемого значения объекта функции, который будет добавлен в коллекцию |
| Аргументы | Список аргументов объекта функции, который будет добавлен в коллекцию |

| Параметр | Тип | Описание |
| --- | --- | --- |
| f | std::function\<R(Args...)> | Объект функции для добавления в коллекцию |

### ReturnValue

Ссылка на себя

## См. также

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(T\&&) method


Добавляет делегаты указанного временного объекта MulticastDelegate в коллекцию делегатов. Позволяет подключать результат приведения к типу делегата события, например connect(static_cast<Handler>(lambda)), что соответствует тому, как переводится код C# вида 'event += ((a, b) => ...)'.

```cpp
template<class T,typename std::enable_if< std::is_same< T, MulticastDelegate >::value, int >::type> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(T &&other)
```


| Параметр | Описание |
| --- | --- |
| T | Должен быть точно MulticastDelegate (только rvalue); ограничено так, чтобы другие вызываемые объекты всё ещё разрешались к [connect(Callback)](./) |

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | T\&& | Временный экземпляр класса MulticastDelegate для добавления в коллекцию делегатов |

### ReturnValue

Ссылка на себя

## См. также

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
