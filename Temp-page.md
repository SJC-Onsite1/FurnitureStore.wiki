# Data Design
## Описание
1. [Design tools](#tools)
2. [Entities](#entities)
3. [Entities description](#entities_desc)
4. [Table Relationships](#relations)
5. [Model](#model)

## <a name="tools"></a>Модель данных
The CASE-tool Sybase PowerDesigner 16.5.0.3982. was used to create a database model.
## <a name ="entities"> </a> Entities
All entities names corresponds to the names of tables in the database.
Entities:
 * [User]()
 * [Role]()
 * [Order]()
 * [OrderUnit]()
 * [Status]()
 * [Feedback]()
 * [Bonus]()
 * [Sale]()
 * [PaymentContract]()
 * [PaymentScheme]()
 * [PaymentType]()
 * [Payment]()
 * [ProductCatalogUnit]()
 * [ProductTemplate]()
 * [Module]()
 * [Provider]()
 * [Request]()
 * [RequestUnit]()
 * [Cargo]()
 * [WayBill]()
 * [CargoUnit]()
 * [StorageModuleUnit]()

## <a name = "entities_desc"> </a> Entities description
This section describes in detail the entities of the database model. Characteristics of entities is represented in the following form:
* Title
* Data Type
* Semantic values

Description attribute format:
*  _**The name of the attribute in the database**_:  _**Data Type**_

### User (User)
Attributes:
* User identifier (UserId): Integer
* User login (Login): VarChar(50)
* User password (Password): VarChar(50)
* User name (Name): VarChar(50)
* User surname (Surname): VarChar(50)
* Electronic mail (Email): VarChar(50)<br/>

**User identifier** - unique identifier for each user within the system.<br/>
**User login** - unique symbolic identifier for each user within the system.<br/>
**User password**  - a string of characters used for user authentication to prove identity.<br/>
**User name** - user name entered at registration.<br/>
**User surname** - user surname entered at registration.<br/>
**Electronic mail* - e-mail which can used for communication with a user.<br/>

### Role (Role)
Attributes:
* Role identifier (RoleId): Integer
* Role name (RoleName): VarChar(50)<br/>

**Role identifier** - unique identifier for each user's role within the system.<br/>
**Role name** - unique symbolic identifier for each user's role within the system.<br/>

### Order (Order)
Attributes:
* Order identifier (OrderId): Integer
* Order date (OrderDate): Date
* Date of order execution (ExecutionDate): Date

**Order identifier** - unique identifier for each user's order within the system.<br/>
**Order date** - registration time of the order in system.<br/>
**Date of order execution** - execution time of the order in system.<br/>

### Order unit (OrderUnit)
Attributes:
* Order unit identifier (OrderUnitId): Integer
* Order unit cost (OrderUnitCost): Integer

**Order unit identifier** - unique identifier for each order unit within the system.<br/>
**Order unit cost** - cost of goods (order unit). This field is evaluated once during the ordering process and remains unchanged rest of time.<br/>

### Order status (Status)
Attributes:
* Order status identifier (StatusId): Integer
* Status name (StatusName): VarChar(50)<br/>

**Order status identifier** - unique identifier for each order status within the system.<br/>
**Status name** - unique symbolic identifier for each order status within the system.<br/>

### Feedback (Feedback)
Attributes:
* Feedback identifier (FeedbackId): Integer
* Feedback text (Text): VarChar(512)
* Feedback date (FeedbackDate): Date
* Feedback product rating (Range): Integer

**Feedback identifier** - unique identifier for each feedback about purchased product within the system.<br/>
**Feedback text** - feedback text which describes the quality of the product.<br/>
**Feedback date** - a time when the feedback was written.<br/>
**Feedback product rating** - product quality assessment.<br/>

### Personal discount (Bonus)
Attributes:
* Personal discount identifier (BonusId): Integer
* Total value of purchases (SumBound): Decimal
* Percentage discount (Percentage): Decimal

**Personal discount identifier** - unique identifier for each personal discount within the system.<br/>
**Total value of purchases** - minimum total cost of purchases for receiving the personal discount.<br/>
**Percentage discount** - discount percentage for the user for any types of products.<br/>

### General discount (Sale)
Attributes:
* General discount identifier (SaleId): Integer
* Start time (StartTime): Date
* End time (EndTime): Date
* General discount percentage (PercentageSale): Decimal

**General discount identifier** - unique identifier for each general discount within the system.<br/>
**Start time** - start time for discount. Taken into account when ordering.<br/>
**End time** - discount expiration time. Taken into account when ordering.<br/>
**General discount percentage** - discount for a group of goods.<br/>

### Payment contract (PaymentContractId)
Attributes:
* Payment contract identifier (PaymentContractId): Integer

**Payment contract identifier** - unique identifier for each payment contract within the system.<br/>

### Payment scheme (PaymentScheme)
Attributes:
* Payment scheme identifier (PaymentSchemeId): Integer
* Payment period (Term): Date
* Penalty (Penalty): Decimal
* Frequency of payments(Cycle): Date
* Interest rate (InterestRate): Decimal

**Payment scheme identifier** - unique identifier for each payment scheme within the system.<br/>
**Payment period** - period for which payment is extended for the purchase.<br/>
**Penalty** - .<br/>
**Frequency of payments** - frequency of payment of the order under the contract.<br/>
**Interest rate** - is the rate at which interest is paid by customers.<br/>

### Тип оплаты товара (PaymentType)
Атрибуты:
* Идентификатор типа оплаты товара (PaymentTypeId): Integer
* Название типа (TypeName): VarChar(50)

**Идентификатор типа оплаты товара** - уникальное значение для каждого типа оплаты товара в рамках системы.<br/>
**Название типа** - название типа оплаты товара. Например: кредит, рассрочка, единоразовый платеж.<br/>

### Платеж (Payment)
Атрибуты:
* Идентификатор платежа (PaymentId): Integer
* Дата платежа (PaymentDate): Date
* Сумма платежа (PaymentSum): Decimal

**Идентификатор платежа** - уникальное значение для каждого платежа в рамках системы.<br/>
**Дата платежа** - время оплаты покупателем платежа в рамках контракта на оплату.<br/>
**Сумма платежа** - денежные средства внесенный покупателем в рамках оплаты товара в рамках контракта.<br/>

### Товар (ProductCatalogUnit)
Атрибуты:
* Идентификатор товара (ProductCatalogUnitId): Integer
* Название товара (ProductName): VarChar(50)
* Цена товара (ProductCost): Decimal
* Наценка на товар (MarginCoefficient): Decimal

**Идентификатор товара** - уникальное значение для каждого товара в рамках системы.<br/>
**Название товара** - уникальное символьное значение для каждого товара в рамках системы.<br/>
**Цена товара** - предположительная цена готового товара.<br/>
**Наценка на товар** - наценка на товар делаемая производителем товара при продаже.<br/>

### Шаблон товара (ProductTemplate)
Атрибуты:
* Идентификатор шаблона товара (ProductTemplateId): Integer
* Количество модулей (ModulesNumber): Integer

**Идентификатор шаблона товара** - уникальное значение для каждого шаблона товара в рамках системы.<br/>
**Количество модулей** - количество модулей данного типа необходимых для сборки мебели.<br/>

### Модуль мебели (Module)
Атрибуты:
* Идентификатор модуля мебели (ModuleId): Integer
* Тип модуля (ModuleType): VarChar(50)

**Идентификатор модуля мебели** - уникальное значение для каждого модуля в рамках системы.<br/>
**Тип модуля** - уникальное символьное значение для каждого модуля в рамках системы.<br/>

### Провайдер (Provider)
Атрибуты:
* Идентификатор провайдера (ProviderId): Integer
* Название провайдера (ProviderName): VarChar(50)
* Телефон (Phone): VarChar(50)
* Адрес электронной почты (ProviderEmail): VarChar(50)
* Почтовый индекс (ZIPcode): VarChar(50)

**Идентификатор провайдера** - уникальное значение для каждого провайдера в рамках системы.<br/>
**Название провайдера** - уникальное символьное значение для каждого провайдера в рамках системы.<br/>
**Телефон** - контактный телефон для связи с провайдером.<br/>
**Адрес электронной почты** - контактный адрес электронной почты для связи с провайдером.<br/>
**Почтовый индекс** - почтовый индекс провайдера.<br/>

### Запрос провайдеру (Request)
Атрибуты:
* Идентификатор запроса (RequestId): Integer
* Дата запроса (RequestDate): Date

**Идентификатор запроса** - уникальное значение для каждого запроса к провайдеру в рамках системы.<br/>
**Дата запроса** - дата запроса к провайдеру проиводимого компанией по сборке и продаже мебели.<br/>

### Пункт запроса (RequestUnit)
Атрибуты:
* Идентификатор пункта запроса (RequestUnitId): Integer
* Количество модулей (RequestModuleCount): Integer

**Идентификатор пункта запроса** - уникальное значение для каждого пункта запроса в рамках системы.<br/>
**Количество модулей** - запрашиваемое количество модулей.<br/>

### Груз (Cargo)
Атрибуты:
* Идентификатор груза (CargoId): Integer
* Наценка на груз (CargoMarginCoefficient): Decimal

**Идентификатор груза** - уникальное значение для каждого груза в рамках системы.<br/>
**Наценка на груз** - наценка на груз провайдером.<br/>

### Путевой лист (WayBill)
Атрибуты:
* Идентификатор путевого листа (WayBillId): Integer
* Дата отправки груза (DepartureDate): Date
* Дата прибытия груза (DeliveryDate): Date
* Цена доставки (DeliveryCost): Decimal

**Идентификатор путевого листа** - уникальное значение для каждого путевого листа в рамках системы.<br/>
**Дата отправки груза** - дата отправки груза провайдером.<br/>
**Дата прибытия груза** - дата доставки груза компании.<br/>
**Цена доставки** - цена доставки груза компании.<br/>

### Поставляемый модуль (CargoUnit)
Атрибуты:
* Идентификатор поставляемого модуля (CargoUnitId): Integer
* Количество единиц поставляемого модуля (Count): Integer
* Цена поставляемого модуля (Cost): Decimal

**Идентификатор поставляемого модуля** - уникальное значение для каждого поставляемого модуля в рамках системы.<br/>
**Количество единиц поставляемого модуля** - количесто единиц данного модуля в грузе.<br/>
**Цена поставляемого модуля** - цена модуля устанавливаемая провайдером.<br/>

### Склад модулей (StorageModuleUnit)
Атрибуты:
* Идентификатор модуля на складе (StorageModuleUnitId): Integer
* Количество единиц модулей (ModuleCount): Integer
* Цена единицы модуля (UnitCost): Decimal
* Дата поставки (DateOfDelivery): Date

**Идентификатор модуля на складе** - уникальное значение для каждого модуля на складе в рамках системы.<br/>
**Количество единиц модулей** - количество единиц модулей на складе в текущий момент времени.<br/>
**Цена единицы модуля** - текущая цена единицы модуля.<br/>
**Дата поставки** - дата поставки модуля на склад.<br/>

## <a name = "relations"> </a> Table Relationships

1. **Связь провайдер-пользователь.** Провайдер может иметь несколько пользователей. Тип связи - один ко многим.
2. **Связь провайдер-запроса.** Провайдеру может быть направлено несколько запросов. Тип связи - один ко многим.
3. **Связь провайдер-груз.** Провайдер может формировать несколько грузов. Тип связи - один ко многим.
4. **Связь провайдер-модуль.** Провайдер может иметь поставлять несколько типов модулей. Тип связи - один ко многим.
5. **Связь груз-поставляемый модуль.** Груз состоит из одного или более разных поставляемых модулей. Тип связи - один ко многим.
6. **Связь груз-путевой груз.** Груз имеет один путевой лист. Тип связи - один к одному.
7. **Связь запрос-пункт запроса.** Запрос имеет один или более разных пунктов запроса. Тип связи - один ко многим.
8. **Связь пользователь-роль пользователя.** Пользователь имеет одну роль. Тип связи - многие к одному.
9. **Связь пользователь-персональная скидка пользователя.** Пользователь может иметь одну персональную скидку. Тип связи - многие к одному.
10. **Связь пользователь-заказ.** Пользователь может иметь несколько заказ. Тип связи - один ко многим.
11. **Связь заказ-контракт на оплату товара.** Заказ имеет один контракт на оплату. Тип связи - один к одному.
12. **Связь контракт на оплату товара-платеж.** Контракт на оплату товара предусматривает несколько платежей. Тип связи - один ко многим.
13. **Связь контракт на оплату товара-схема оплаты товара.** Контракт на оплату товара имеет одну схему оплаты. Тип связи - многие к одному.
14. **Связь схема оплаты-тип оплаты.** Схема оплаты имеет один тип оплат. Тип связи - многие к одному.
15. **Связь заказ-единицы заказа.** Заказ может иметь несколько единиц заказа. Тип связи - один ко многим.
16. **Связь единица заказа-статус заказа.** Единица заказа имеет один статус в любой момент времени. Тип святи - многие к одному.
17. **Связь единица заказа-товар.** Единица заказа имеет один товар. Тип связи - многие к одному.
18. **Связь товар-скидка.** Товар может иметь одну скидку. Тип связи - многие к одному.
19. **Связь польватель-отзыв.** Пользователь может оставить несколько отзывов. Тип связи - один ко многим.
20. **Связь товар-отзыв.** Товар может иметь несколько отзывов. Тип связи - один ко многим.
21. **Связь товар-шаблон товара.** Товар состоит из нескольких шаблонов товара (запчастей). Тип связи - один ко многим.
22. **Связь шаблон товара-модуль.** Шаблона товара состоит из одного модуля. Тип связи - многие к одному.
23. **Связь модуль-склад модулей.** Модуль может находится только в одном месте на складе. Тип связи - один к одному.
24. **Связь пункт запроса-модуль.** Пункт запроса содержит один модуль. Тип связи - один к одному.
25. **Связь поставляемый модуль-модуль.** Поставляемый модуль содержит один модуль. Тип связи многие к одному.

## <a name = "model"> </a> Model
![Пользовательская часть](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/User.PNG)
![Провайдерская часть](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/Provider.PNG)
![Платежи](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/Payment.PNG)
