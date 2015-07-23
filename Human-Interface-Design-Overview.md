This section provides a general description of **web pages**, that we plan to use in our project, and **navigation** between them.

There were defined **three types of users** in the system during the  process of decomposition: company user, provider user and customer. 

Also we made a decision to add **administrator** to perform managment of the system . 

Each type of user will have a list of available actions and, therefore, a list of available web pages.
 
For navigation ease, hereinafter descriptions of this pages will be separated on  **four following sections**:


Pages available for:

 - [administrators](#admin_pages)
 - [company users](#company_pages)
 - [provider users](#provider_pages)
 - [customers](#user_pages)


It should be mentioned, that there is a type of pages available for **all types of users**:

- [authorization / registration page](#auth)


### <a name="admin_pages"></a>Pages available for administrators:

- [product catalog management page](#product_catalog_management)
- [sales managment page](#sales_management)
- [bonuses management page](#bonus_management)
- [payment schemes management page](#payment_scheme_management)
- [feedbacks management page](#feedback_management)
- [users administration page](#user_managment)


### <a name="company_pages"></a>Pages available for company users:
- [company profile](#company_profile)
- [orders management page](#order_list)
- [catalog of modules](#module_list)
- [catalog of products](#product_catalog)
- [request registration page](#request_page_company)
- [list of providers](#supplier_info)


### <a name="provider_pages"></a>Pages available for provider users:
- [provider profile](#provider_profile)
- [requests management page](#request_page)
- [reports management page](#reports)
- [list of provided modules](#modules)

### <a name="user_pages"></a>Pages available for customers:
- [personal profile](#user_profile)
- [list of orders](#orders_user)
- [catalog of products](#product_catalog)
- [products info pages](#product_info)
- [shipping cart](#bucket)


### <a name="auth"></a>Authorization / registration page

On this page there are two options to enter: to sign in and to sign up.
If guest chooses the first option, than it is required to input login and password. After that user will see personal profile.

In the second case you need to fill  the registration form with the requested information (name, login, password, etc.).
It should be mentioned that this type of signing up registrates only customers. Administrator adds other types of users in the system by himself.

After that user will see his personal profile too.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/sign%20in.JPG)
![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/sign%20up.JPG)

### <a name="company_profile"></a>Company profile

Company profile includes personal information of user, including some log messages, and the set of 
elements that refer to the company's services: page of orders management, list of provider, catalog of modules, catalog of products.
![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/company%20user%20profile.JPG)

### <a name="order_list"></a>Orders management page

This page shows a list of incoming orders and gives an opportunity to expand each order to watch order info.

It also provides abilities to check presence of modules required to fill an order and:
- show status "no modules" and give user the ability to make a request if modules
- set date, when the order will be ready, and change order status to "in progress" if modules are present
 right now. This action also causes sending  of request  to the provider at the same time.
- when the order is ready, change status on "Done".

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/order%20management.JPG)
![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/order%20info.JPG)


### <a name="module_list"></a>Catalog of modules

It displays a list of modules with their images and the number of items in storage.

In case of the absence of items in storage,  it displays "Not available" notion and it 
is possible  to order items by entering a numder and clicking on the appropriate button.

After that, inscriprtion displays the approximate date of delivery near the module description.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/modules%20company.JPG)

### <a name="product_catalog"></a>Catalog of products

Is a list of products with images. Each product item has a button "Add to cart".

Each element is clickable. Click action causes  product info page opening.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/products%20company.JPG)
![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/catalog1.JPG)
### <a name="request_page_company"></a>Request registration page

It allows you to add modules, enter number of item to each of them , choose a provider and submit a reply.

In the case if you came on this page from catalog of modules, module will be already chosen by default. It will be required only to enter the number of items and to specify a provider.

In the case if you came on this page from order management page, you need to choose only a provider.
![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/request%20form.JPG)

### <a name="supplier_info"></a>List of providers

Page displays a  list of providers. Each of them contains name and a list of provided modules.

It is possible to make a reply to any provider by clicking the appropriate button near provider's descritpion.
![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/providers.JPG)
### <a name="provider_profile"></a>Provider's Profile

Provider's profile includes personal information  and the set of elements that refer to  services available to them: a list of provided modules, 
replies management page and reports management page.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/provider%20profile.JPG)
### <a name="request_page"></a>Requests management page

Shows a  list of requests. Each of them can be executed by entering the date of arrival, the cost of delivery and clicking on the appropriate button.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/requests%20management.JPG)

### <a name="reports"></a>Reports management page

On this page provider user can watch reports about all delivered shipments. To form the report provider should enter period about which he wants to know something.
He will see info about all delivered shipments and a sum of profit provider gained.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/reports%20management.JPG)

### <a name="modules"></a>List of provided modules

Represents a list of modules. Provider user can customize it by adding and deleting items. 
When you add module, you should input its cost and choose a type.

You can also delete items.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/provided%20modules.JPG)

### <a name="user_profile"></a>Personal profile

It includes personal information and a set of elements that refer to the services available for a customer: a list of orders, product catalog and a shopping cart.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/Customer%20profile.JPG)

### <a name="orders_user"></a>List of orders

Shows a list of registered orders with the status of their execution.

You expand each element to watch info about each of them.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/order%20management.JPG)


### <a name="product_info"></a> Product Information

Contains product info, the list of modules, the price, discount and a list of feedbacks.

It is possible to add your feedback.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/product%20info.JPG)

### <a name="bucket"></a>Shopping cart
Shows a  list of chosen products, their number and total price. It is possible to remove an item and register your order.
![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/shopping%20cart.JPG)
### <a name="product_catalog_management"></a>Product catalog management page

Displays a list of products with information about them.

The administrator has the right to add, edit or remove items from the database.

When he clicks on "Add" button, pop up shows up with fields in which is possible to enter info about the product.

In the case of a clicking "Delete" button pop up asks you to confirm the operation.


### <a name="sales_management"></a>Sales managment page

Displays a list of sales with the information about each of them (time until it ends, the list of products, the amount of discount).

It is possible to add a new sale, edit or remove one of the existing ones.

### <a name="bonus_management"></a>Bonuses management page

Displays a listo f bonuses with information about each of then (sum of products bought by customer, the size of the discount).

It is possible to add a new bonus, edit or remove one of the existing ones.


### <a name="payment_scheme_management"></a>Payment schemes management page

Displays a list of of schemes for calculating the information for payment contract (time, cycle, percent).

It is possible to add a new scheme, edit or delete one of the existing ones.

### <a name="feedback_management"></a>Feedback managment page

The page displays a list of all the feedbacks left in the system, ordered by time.

The administrator has the ability to remove any of them.

### <a name="user_managment"></a>Users management page

The page displays a list of all users in the system.

Administrator can change the role to any user from the list.

![](https://github.com/SJC-Onsite1/FurnitureStore/blob/master/SpecificationImage/management%20page%20template.JPG)

## Use case diagram
![](https://github.com/vviital/SCJ_Images/blob/master/Use%20Case.png)