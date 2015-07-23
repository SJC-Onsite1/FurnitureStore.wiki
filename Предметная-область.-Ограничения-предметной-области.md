# Domain area description
## Description
1. [General entities](#GeneralEntities)
2. [Entities description](#EntitiesDescription)
3. [Domain area limitations](#DomainAreaLimitations)
4. [UML diagram](#UMLDiagram)

## <a name = "GeneralEntities"> </a> General entities
A series of entities was selected in our solution:
* [A user of a system](#User)
* [User's role](#Role)
* [Client's order](#Order)
* [Client's payment](#Payment)
     * Payment Contract
     * Payment Scheme
     * Payment type
     * Payment
* [Order status](#Status)
* [User's personal sale](#Bonus)
* [General product's sale](#Sale)
* [Product (Furniture)](#Product)
* [Product's feedback](#Feedback)
* [Product's modules](#Module)
* [Provider](#Provider)
* [Shipment](#Shipment)
* [Waybill](#Waybill)
* [Module's request](#Request)
* [Provider's report](#Report)


## <a name = "EntitiesDescription"> </a> Entities description
### <a name = "User"> </a> A user of a system
A user of a system is an any person, which is registered at this resource.
The user can be characterized by his own login in our system. Depending on the role there are three types of users: client, company administrator, provider administrator. The difference between users is described in section _**User's role**_

### <a name = "Role"> </a> User's role
In our domain area we decided to have three types of users. In the future we will call these types of users as users with different roles.

Roles:
* Client (buyer). The client can:
     * Form the order to buy one or more product  
     * Make a payment with its own payment contract on this product
     * Leave a feedback on product
* Company administrator. The company administrator can:
     * Add new administrators in our system
     * Make a requests on different modules to providers
     * Set up different statuses on client's orders
     * Cancel user's orders
     * Delete users in the system
     * Delete feedbacks on products
* Provider administrator(provider). The provider administrator can:
     * Form shipments by company's requests
     * Form reports
     * Inform the company about different modules
     * Form waybills with shipments

### <a name = "Order"> </a> Client’s order
A client can make order, which should include one or more product. An order can be in a few statements, which are called statuses.
The difference between statuses is described in section _**Order status**_

### <a name = "Payment"> </a> Client’s payment
After the user makes order, he should pay this order. There is a payment contract for this. In our system there is a flexible choice of payment schemes. There are different types of payments( payment by installments, credit, single payment) with the cycle date selection ( day, week, month and etc.).

### <a name = "Status"> </a> Order status
Order can have three types of state( different phases of process):
 1. Order isn’t processes (waiting status). This phase is selected then there is needed modules on the company's storage.
 2. In process. A phase of assembly.
 3. Complete. The product is ready and user can make payments.


### <a name = "Bonus"> </a> User's personal sale
There is a possibility to appoint different personal bonuses for users. Then the person makes order on a specific sum of money, he gets an initial discount(sale). After this a percentage of discount can be modified. It depends on sum of orders for a period of time.

### <a name = "Sale"> </a> General product's sale
In our system there are different types of stocks. For example, a sale(discount) can be setted up for some types of product for a period of time(day, week). This sale can be summed with user's personal bonuses.

### <a name = "Product"> </a> Product (furniture)
Product consist of different modules. This product is characterized by a name and a cost. 
Products can be ordered by a variety of consumers.
### <a name = "Feedback"> </a> Feedback
Users can post feedback about products which they bought before. Feedback has a rating on a scale from one to five. (1 - bad, 2 - satisfactorily, 3 - fine, 4 - good, 5 - excellent). Feedback also contains the text left by user.
### <a name = "Module"> </a> Module
Furniture module - a basic component of furniture which is sold in the system. The module is characterized by the type and cost. Modules are delivered by providers.
### <a name = "Provider"> </a> Provider (modules provider)
The provider is characterized by the official name. Each provider have a single operator, which accepts requests.
Provider can:
 * Forming shipment on-demand company.
 * Forming a report on the supply of products.
 * Inform the company about the available modules.
 * Forming waybill to shipment.

### <a name = "Shipment"> </a> Shipment
The shipments are formed by the providers. The shipments consists of a list ordered modules.
### <a name = "Waybill"> </a> Waybill
Waybill is attached to shipment. Waybill includes the departure date, and delivery date, and also delivery cost.
### <a name = "Request"> </a> Request to provider
In case of shortage of modules, company can order new modules. To do this, company may send request to the provider. The request consists of a list of modules that sells provider.
### <a name = "Report"> </a> Report
The provider can generate reports about products for a period of time to obtain the statistical data for the period.(profits, the number of sold modules, etc.)

## <a name = "DomainAreaLimitations"> </a> Domain restrictions

1. User login is unique within the system.
2. The user must have a role in the system (his behavior is regulated).
3. Registration date of the order does not exceed the order execution date.
4. Order always has any status.
5. Customer's payment must be linked to a particular order.
6. Commencement of the general discount does not exceed the end date.
7. All prices in the system are positive.
8. The provider name is unique within the system.


## <a name = "UMLDiagram"> </a> UML diagram 
![Class diagram](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/ClassDiagramBuisnessModel.jpg)
