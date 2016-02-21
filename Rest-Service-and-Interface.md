# Initial Situation
![](https://github.com/halwaxt/bic4-sam/blob/master/tradingService.png)

Aboves image shows the overall architecture of the trading architecture, implemented in the SAM course. To make it short: There are different clients, interacting with client-side angular-applications in any browser, which interact by http-requests with the rest-interface of the bank service. The trading service is interacting with the database, which holds data about the customers and their shares - together with replicated data of the stock service. There are a number of workers, which interact with the database (in this case with the "orders", which have to be processed), and one worker, which replicates the information of the stock service on a regular basis. The clients are polling their orders from the bank service and give the customers information about the orders.

## REST Server Interface
![](https://github.com/halwaxt/bic4-sam/blob/master/tradingServiceMarked2.png)

This section describes the rest-interface which is provided by the bank service.

For every different main-route (e.g. /authenticate, /customers, /shares, /companies, /orders) there exists one *Resource.java file, which looks like the following:

```java
@PermitAll
@Path("/customers")
@Stateless
@XmlRootElement
@TransactionManagement(TransactionManagementType.CONTAINER)
public class CustomerResource{
	@EJB
	private CustomerService customerService;

	@EJB
	private CustomerDTOMapper customerDTOMapper;

	@Path("/")
	@GET
	@Produces("application/json")
	public ArrayList<CustomerDTO> getCustomers(String customerName) {
           ResponseDTO responseDTO = new ResponseDTO();
           // some code
  
           List<Customer> customerList = customerService.getCustomer(customerName);
           List<CustomerDTO> customerDTOList= customerDTOMapper.mapToCustomerDTOList(customerList);
	   
           responseDTO.setData(customerDTOList);
	   responseDTO.setStatus(0);
           return responseDTO;
        }
```

and uses the following response-object.
```java
@XmlRootElement
public class ResponseDTO<T> implements Serializable {

	private T data;
	private int status;

	public T getData() {
		return data;
	}

	public void setData(T data) {
		this.data = data;
	}

	public int getStatus() {
		return status;
	}

	public void setStatus(int status) {
		this.status = status;
	}

}
```

### Routes

#### Authenticate

##### POST /authenticate
This route is used by the client to authenticate. It is both used by the customer and the employee. The body looks like the following

Request:
```json
{
    "username": "username",
    "password": "password"
}
```

Response - 200: 
```json
{
    "status": "OK"
}
```

The method behind validates the data and returns an session key, which is part of every following request (either as a cookie or as a request header). 

#### Logout

##### POST /logout
This route is used by the client to logout.

Request:
```json
{
}
```

Response - 200: 
```json
{
    "status": "OK"
}
```

The method behind validates the data and deletes the session key.

#### Companies

##### GET /companies
This route returns all companies, together with the necessary information for a list as an overview for the client.
Response - 200: 
```json
[{
    "name": "companyName",
    "shares": 100,
    ...
}]
```

##### GET /companies/:symbol
This route returns the company which corresponds to the symbol. The information is more detailed than the one, give in the list

Response - 200: 
```json
{
    "name": "companyName",
    "shares": 100,
    "history": [{
        ...
    }],
    ...
}
```

##### POST /companies/:symbol/buy
This route is used to buy shares of a company.

Request:
```json
{
    "shares": 500
}
```

Response - 200: 
```json
{
    "status": "OK"
}
```

The method behind makes some basic validations and creates an order, which is stored in the database and will be processed by one of the worker.

##### POST /companies/:symbol/sell
This route is used to sell shares of a company.

Request:
```json
{
    "shares": 500
}
```

Response - 200: 
```json
{
    "status": "OK"
}
```

The method behind makes some basic validations and creates an order, which is stored in the database and will be processed by one of the worker.

#### Orders

##### GET /orders
This route returns the orders of the customer/eployee.

Response - 200: 
```json
[{
    "companyName": "companyName",
    "shares": 100,
    "state": "inProgress",
    ...
}]
```

##### GET /orders/newState
This route returns the orders, which state has changed since the last request. This can be used as a polling request, which gives information about new order-states.

Response - 200: 
```json
[{
    "companyName": "companyName",
    "shares": 100,
    "state": "inProgress",
    ...
}]
```

#### customers

##### GET /customers
This route is used by the employees and gives a basic list of his customers. The valid filters (queryParamters) are:
* id
* customerName
* userName
* sharesFrom
* sharesTo 

Response - 200: 
```json
[{
    "id": 1
    "customerName": "customerName",
    "username": "username",
    "depot": 500000,
    "shares": [{
        "companyName": "companyName",
        "shares": 500
    }],
    ...
    "actions": [{
        "type": "buy",
        "companyName": "companyName",
        "shares": 5,
        "state": "completed"
    }],
    ...
}]
```

##### GET /customers/:id
This route is used by the employees and give information about one customer, but also for customers themself to get information about their current portfolio.

Response - 200: 
```json
{
    "id": 1,
    "customerName": "customerName",
    "username": "username",
    "shares": [{
        "companyName": "companyName",
        "shares": 500
    }],
    ...
}
```

##### POST /customers/:id/buy
This route is used to buy shares of a company for a specific customer.

Request:
```json
{
    "shares": 500
}
```

Response - 200: 
```json
{
    "status": "OK"
}
```

The method behind makes some basic validations and creates an order, which is stored in the database and will be processed by one of the worker.

##### POST /customers/:id/sell
This route is used to sell shares of a company for a specific customer.

Request:
```json
{
    "shares": 500
}
```

Response - 200: 
```json
{
    "status": "OK"
}
```

The method behind makes some basic validations and creates an order, which is stored in the database and will be processed by one of the worker.

##### POST /customers
This route is used by the employee to create a customer.

Request:
```json
{
    "id": 1,
    "customerName": "customerName",
    "username": "username",
    "password": "password"
}
```

#### bank

##### GET /bankInformation
This route is used by the emplyees to get information about their bank, e.g. how much can be invsted.

Response - 200: 
```json
{
    "availableMoney": 500000,
    ...
}
```

### Service
The rest is done in the service itself, which is described in the next chapter.

## REST Server Architecture
![](https://github.com/halwaxt/bic4-sam/blob/master/tradingServiceMarked.png)

This section describes the main part of the application - the bank service. By its rest-interface, the bank service is used by the clients to get information about orders, to buy and sell shares, and to process any other interactions by customers and employees.