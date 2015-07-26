To start working with a web application a person have to login or sign up. There are different types of users there.

That's why we have a role separation in our web application.
There are four following roles:

- Client
- Company administrator
- Site administrator
- Provider

In database each user has it's own role. If anonymous user signs up, he becomes a customer by default.
## Client.
Under the client we should understand a simple user, who becomes a buyer of some products in our shop.
The client can perform different actions in system:
- Look through the catalog with different products
- Browse a single product in the shop
- Look through the feedbacks of other users about different products
- Make order, which contains different products
- Pay formed order, which has its own payment contract
- Look through its own profile with general info about himself
- Browse a list of all orders with their order statuses

## Company administrator

The company administrator can perform the following actions in our system:
- Change (delete or update) the list of represented products at the moment
- Determine a stock on a single kind of product with start time and end time
- Edit the client bonus program
- Browse modules on a company storage
- Make requests of missing modules to different providers 
- Process user’s orders  
- Update each order status
- Look through and change the list of providers

The company administator also can delete negative feedbacks of different products.
## Site administrator
Site administator's functions:
- Administer user's accounts in system

## Provider
In our system a provider interacts with the company administrator with the help of requests.
A provider has its own functions in system:
- Process the requests from the company
- Form shipments from different types of modules
- Send shipments to company with the date of dispatch and the date of arrival
- Store the reports about formed shipments
- Form the waybills
