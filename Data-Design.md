# Data Design
## Описание
1. [Design tools](#tools)
2. [Entities](#entities)
3. [Entities description](#entities_desc)
4. [Table Relationships](#relations)
5. [Model](#model)

## <a name="tools"></a>Design tools
The CASE-tool Sybase PowerDesigner 16.5.0.3982. was used to create a database model.
## <a name ="entities"> </a> Entities
All entities names corresponds to the names of tables in the database.
Entities:
 * [User](#User)
 * [Role](#Role)
 * [Order](#Order)
 * [OrderUnit](#OrderUnit)
 * [Status](#Status)
 * [Feedback](#Feedback)
 * [Bonus](#Bonus)
 * [Sale](#Sale)
 * [PaymentContract](#PaymentContract)
 * [PaymentScheme](#PaymentScheme)
 * [PaymentType](#PaymentType)
 * [Payment](#Payment)
 * [ProductCatalogUnit](#ProductCatalogUnit)
 * [ProductTemplate](#ProductTemplate)
 * [Module](#Module)
 * [Provider](#Provider)
 * [Request](#Request)
 * [RequestUnit](#RequestUnit)
 * [Shipment](#Shipment)
 * [WayBill](#WayBill)
 * [ShipmentUnit](#ShipmentUnit)
 * [StorageModuleUnit](#StorageModuleUnit)

## <a name = "entities_desc"> </a> Entities description
This section describes in detail the entities of the database model. Characteristics of entities is represented in the following form:
* Title
* Data Type
* Semantic values

Description attribute format:
*  _**The name of the attribute in the database**_:  _**Data Type**_

### <a name ="User"> </a> User (User)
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

### <a name ="Role"> </a> Role (Role)
Attributes:
* Role identifier (RoleId): Integer
* Role name (RoleName): VarChar(50)<br/>

**Role identifier** - unique identifier for each user's role within the system.<br/>
**Role name** - unique symbolic identifier for each user's role within the system.<br/>

### <a name ="Order"> </a> Order (Order)
Attributes:
* Order identifier (OrderId): Integer
* Order date (OrderDate): Date
* Date of order execution (ExecutionDate): Date

**Order identifier** - unique identifier for each user's order within the system.<br/>
**Order date** - registration time of the order in system.<br/>
**Date of order execution** - execution time of the order in system.<br/>

### <a name ="OrderUnit"> </a> Order unit (OrderUnit)
Attributes:
* Order unit identifier (OrderUnitId): Integer
* Order unit cost (OrderUnitCost): Integer

**Order unit identifier** - unique identifier for each order unit within the system.<br/>
**Order unit cost** - cost of goods (order unit). This field is evaluated once during the ordering process and remains unchanged rest of time.<br/>

### <a name ="Status"> </a> Order status (Status)
Attributes:
* Order status identifier (StatusId): Integer
* Status name (StatusName): VarChar(50)<br/>

**Order status identifier** - unique identifier for each order status within the system.<br/>
**Status name** - unique symbolic identifier for each order status within the system.<br/>

### <a name ="Feedback"> </a> Feedback (Feedback)
Attributes:
* Feedback identifier (FeedbackId): Integer
* Feedback text (Text): VarChar(512)
* Feedback date (FeedbackDate): Date
* Feedback product rating (Range): Integer

**Feedback identifier** - unique identifier for each feedback about purchased product within the system.<br/>
**Feedback text** - feedback text which describes the quality of the product.<br/>
**Feedback date** - a time when the feedback was written.<br/>
**Feedback product rating** - product quality assessment.<br/>

### <a name ="Bonus"> </a> Personal discount (Bonus)
Attributes:
* Personal discount identifier (BonusId): Integer
* Total value of purchases (SumBound): Decimal
* Percentage discount (Percentage): Decimal

**Personal discount identifier** - unique identifier for each personal discount within the system.<br/>
**Total value of purchases** - minimum total cost of purchases for receiving the personal discount.<br/>
**Percentage discount** - discount percentage for the user for any types of products.<br/>

### <a name ="Sale"> </a> General discount (Sale)
Attributes:
* General discount identifier (SaleId): Integer
* Start time (StartTime): Date
* End time (EndTime): Date
* General discount percentage (PercentageSale): Decimal

**General discount identifier** - unique identifier for each general discount within the system.<br/>
**Start time** - start time for discount. Taken into account when ordering.<br/>
**End time** - discount expiration time. Taken into account when ordering.<br/>
**General discount percentage** - discount for a group of goods.<br/>

### <a name ="PaymentContract"> </a> Payment contract (PaymentContract)
Attributes:
* Payment contract identifier (PaymentContractId): Integer

**Payment contract identifier** - unique identifier for each payment contract within the system.<br/>

### <a name ="PaymentScheme"> </a> Payment scheme (PaymentScheme)
Attributes:
* Payment scheme identifier (PaymentSchemeId): Integer
* Payment period (Term): Date
* Penalty (Penalty): Decimal
* Frequency of payments(Cycle): Date
* Interest rate (InterestRate): Decimal

**Payment scheme identifier** - unique identifier for each payment scheme within the system.<br/>
**Payment period** - period for which payment is extended for the purchase.<br/>
**Penalty** - penalties for failure to pay on time.<br/>
**Frequency of payments** - frequency of payment of the order under the contract.<br/>
**Interest rate** - is the rate at which interest is paid by customers.<br/>

### <a name ="PaymentType"> </a> Payment type (PaymentType)
Attributes:
* Payment type identifier (PaymentTypeId): Integer
* Payment type name (TypeName): VarChar(50)

**Payment type identifier** - unique identifier for each payment type within the system.<br/>
**Payment type name** - unique symbolic identifier for each payment type within the system.<br/>

### <a name ="Payment"> </a> Payment (Payment)
Attributes:
* Payment identifier (PaymentId): Integer
* Payment date (PaymentDate): Date
* Payment sum (PaymentSum): Decimal

**Payment identifier** - unique identifier for each payment within the system.<br/>
**Payment date** - time payment of the order under the contract.<br/>
**Payment sum** - payment amount under the contract.<br/>

### <a name ="ProductCatalogUnit"> </a> Product (ProductCatalogUnit)
Attributes:
* Product identifier (ProductCatalogUnitId): Integer
* Product name (ProductName): VarChar(50)
* Product cost (ProductCost): Decimal
* Margin (MarginCoefficient): Decimal

**Product identifier** - unique identifier for each product within the system.<br/>
**Product name** - unique symbolic identifier for each product within the system.<br/>
**Product cost** - presumably the price of the finished product.<br/>
**Margin** - margin on products. Established by company.<br/>

### <a name ="ProductTemplate"> </a> Product template (ProductTemplate)
Attributes:
* Product template identifier (ProductTemplateId): Integer
* Number of modules (ModulesNumber): Integer

**Product template identifier** - unique identifier for each product template within the system.<br/>
**Number of modules** - number of modules required for the furniture assembly.<br/>

### <a name ="Module"> </a> Module (Module)
Attributes:
* Module identifier (ModuleId): Integer
* Module type (ModuleType): VarChar(50)

**Module identifier** - unique identifier for each module within the system.<br/>
**Module type** - unique symbolic identifier for each module type within the system.<br/>

### <a name ="Provider"> </a> Provider (Provider)
Attributes:
* Provider identifier (ProviderId): Integer
* Provider name (ProviderName): VarChar(50)
* Provider phone (Phone): VarChar(50)
* Electronic mail (ProviderEmail): VarChar(50)
* zip code (ZIPcode): VarChar(50)
* Provider login (Login): VarChar(50)

**Provider identifier** - unique identifier for each provider within the system.<br/>
**Provider name** - unique symbolic identifier for each provider within the system.<br/>
**Phone** - contact phone number for communication with the provider.<br/>
**Electronic mail* - e-mail which can used for communication with the provider.<br/>
**zip code** - zip code provider.<br/>
**Provider login** - login, which provider can use in system.<br/>

### <a name ="Request"> </a> Request for provider (Request)
Attributes:
* Request identifier (RequestId): Integer
* Request date (RequestDate): Date

**Request identifier** - unique identifier for each request within the system.<br/>
**Request date** - date of the request to the provider.<br/>

### <a name ="RequestUnit"> </a> Request unit (RequestUnit)
Attributes:
* Request unit identifier (RequestUnitId): Integer
* Number of modules (RequestModuleCount): Integer

**Request unit identifier** - unique identifier for each request unit within the system.<br/>
**Number of modules** - requested number of modules.<br/>

### <a name ="Shipment"> </a> Shipment (Shipment)
Attributes:
* Shipment identifier (ShipmentId): Integer
* Margin on the cargo (CargoMarginCoefficient): Decimal

**Shipment identifier** - unique identifier for each shipment within the system.<br/>
**Margin on the cargo** - margin on the cargo. Established by provider.<br/>

### <a name ="WayBill"> </a> Waybill (WayBill)
Attributes:
* Waybill identifier (WayBillId): Integer
* Departure date (DepartureDate): Date
* Delivery date (DeliveryDate): Date
* Delivery cost (DeliveryCost): Decimal

**Waybill identifier** - unique identifier for each waybill within the system.<br/>
**Departure date** - shipment departure date.<br/>
**Delivery date** - shipment delivery date.<br/>
**Delivery cost** - price of shipment delivery to the company.<br/>

### <a name ="ShipmentUnit"> </a> Shipment unit (ShipmentUnit)
Attributes:
* Shipment unit identifier (ShipmentUnitId): Integer
* Number of modules (Count): Integer
* Cost (Cost): Decimal

**Shipment unit identifier** - unique identifier for each shipment unit within the system.<br/>
**Number of modules** - the number of supplied module units in the shipment.<br/>
**Cost** - price of the module installed by provider.<br/>

### <a name ="StorageModuleUnit"> </a> Storage (StorageModuleUnit)
Attributes:
* Storage module unit identifier (StorageModuleUnitId): Integer
* Number of modules (ModuleCount): Integer
* Cost (UnitCost): Decimal
* Date of delivery (DateOfDelivery): Date

**Storage module unit identifier** - unique identifier for each module unit in the storage within the system.<br/>
**Number of modules** - current number of supplied module units in the storage.<br/>
**Cost** - current module unit cost.<br/>
**Date of delivery** - the date of delivery module units to the storage.<br/>

## <a name = "relations"> </a> Table Relationships

1. **Relation Provider-Request.** To provider may be sent several requests. Relation type - one to many.
2. **Relation Provider-Shipment.** The provider can generate several shipment. Relation type - one to many.
3. **Relation Provider-module.** The provider may have to supply several types of modules. Relation type - one to many.
4. **Relation Shipment-ShipmentUnit.** The shipment consists of one or more different shipment unit. Relation type - one to many.
5. **Relation Shipment-Waybill.** Shipment has one waybill. Relation type - one to one.
6. **Relation Request-RequestUnit.** Request has one or more different request unit. Relation type - one to many.
7. **Relation User-Role.** The user have a single role. Relation type - many to one.
8. **Relation User-Bonus.** The user can have one personal discount. Relation type - many to one.
9. **Relation User-Order.** The user may make multiple orders. Relation type - one to many.
10. **Relation Order-PaymentContract.** The order has a single contract payment. Relation type - one to one.
11. **Relation PaymentContract-Payment.** The payment contract consists of multiple payments. Relation type - one to many.
12. **Relation PaymentContract-PaymentScheme.** The payment contract provide a single payment scheme. Relation type - many to one.
13. **Relation PaymentScheme-PaymentType.** Payment scheme have a single payment type. Relation type - many to one.
14. **Relation Order-OrderUnit.** The order consists of multiple order units. Relation type - one to many.
15. **Relation OrderUnit-Status.** Order unit have a single status at any time. Relation type - many to one.
16. **Relation OrderUnit-ProductCatalogUnit.** Order unit consist of a single product. Relation type - many to one.
17. **Relation ProductCatalogUnit-Sale.** Product may have a single discount. Relation type - many to one.
18. **Relation User-Feedback.** User can leave some feedback. Relation type - one to many.
19. **Relation ProductCatalogUnit-Feedback.** Product may have a several feedbacks. Relation type - one to many.
20. **Relation ProductCatalogUnit-ProductTemplate.** Product consist of a multiple product template. Relation type - one to many.
21. **Relation ProductTemplate-Module.** Product template represent a single module. Relation type - many to one.
22. **Relation Module-StorageModuleUnit.** Module can be stored in only one location in the storage. Relation type - one to one.
23. **Relation RequestUnit-Module.** Request unit represent a single module. Relation type - one to one.
24. **Relation ShipmentUnit-Module.** Shipment unit represent a single module. Relation type - many to one.

## <a name = "model"> </a> Model
![Пользовательская часть](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/User.PNG)
![Провайдерская часть](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/Provider.PNG)
![Платежи](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/Payment.PNG)
