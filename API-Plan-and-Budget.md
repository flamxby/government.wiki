# Documents
* [API Plan and Budget Document](https://docs.google.com/document/d/1j0Efbul-KBqcFmpHzao0rZW4fhYj_xonnr5Zn-FdMHI/edit?usp=sharing)
* [API Plan and Budget Presentation](https://docs.google.com/presentation/d/1TCTIZIIJMJsu0PmIvIOtS277rxWMp21rsj0TIrzkC7U/edit?usp=sharing)

***

# API Plan and Budget
## API Plan
### Protocols
We use REST API works on HTTP Protocol. Therefore, when we use it, it must be based on the `HTTP` Method, e.g., `GET`, `POST`, `PUT`, `DELETE`.
### Exchange Data Format
JSON (JavaScript Object Notation): A very simple format that has two pieces: **keys and values**
```
 {
    Key: value
 }
```
### Keys & Values Structure
* To registration (service taker sends a `POST` request to the government with request body below in `/user` endpoint).
**Parameters:** No Parameters
**Request Body:**
```
{
  "name": "string",
  "surname": "string",
  "citizen_id": "string",
  "birth_date": "2021-10-16",
  "occupation": "string",
  "address": "string",
  "password": "string"
}
```
**Response Body:** No Response Body
**Group that we test with:** Service Taker

* To log in (service taker sends a `POST` request to the government with request body below in `/login` endpoint).
**Request Headers**
**Content-Type:** application/x-www-form-urlencoded
**Form data:**
username: (your citizen_id)
password: password
If the username and password are correct, an access token will be received.

* To reservation (service taker sends a `POST` (login required) request to the government with request body below in `/reservation` endpoint).
**Parameters:** No Parameters
**Request Body:**
```
{
  "register_timestamp": "2021-10-16T14:12:48.580Z"
}
```
**Response Body:** No Response Body
**Group that we test with:** Service Taker

* Get a specific reservation for users (service taker sends a `GET` request to the government with request body below in `/reservation/{reservation_id}` endpoint).

**Parameters:** reservation_id: integer
**Request Body:** No Request Body
**Response Body:**
```
{
  "reservation_id": 0,
  "register_timestamp": "2021-10-16T14:13:58.679Z",
  "owner": {
    "name": "string",
    "surname": "string",
    "birth_date": "2021-10-16",
    "citizen_id": "string",
    "occupation": "string",
    "address": "string"
  }
}
```
**Group that we test with:** Service Taker

* To cancel (service taker sends a `DELETE` request to the government with request body below in `/reservation/{reservation_id}` endpoint).

**Parameters:** reservation_id: integer
**Request Body:** No Request Body
**Response Body:** No Response Body
**Group that we test with:** Service Taker

* To update/edit (service taker sends a `PUT` request to the government with request body below in `/reservation/{reservation_id}` endpoint).

**Parameters:** reservation_id: integer
**Request Body:**
```
{
    "citizen_id": "", //may not necessary
    "site_name": "", // "Suchon Site" or "OGYH"
    "vaccine_name": "",
    "date": "" // Date.parse format
    "time": "" // Time??
}
```
**Response Body:** No Response Body
**Group that we test with:** Service Taker

For the report taken, we got to decide 2 options
1. Update the vaccinated field to true in the reservation model.
2. Create a report taken from the model and provide the vaccination details of that vaccination in the model (citizen_id, vaccine_taken_name).
We think we should go with choice 2.

* To send the report taken (service site sends a `POST` request to the government with the request body below in `/report-taken`).

**Parameters:** No Parameters
**Request Body:**
```
{
    "reservation_id": 1,
    "citizen_id": "", //may not necessary
    "vaccine_taken_name": "", //may not necessary
    "site_name" "" //may not necessary
}
```
**Response Body:** No Response Body
**Group that we test with:** Service Site

* To get the reservation list on a specific date (service site sends a `GET` request to the government with request body below in `/reservation/{year}/{month}/{day}`).

**Parameters:** No Parameters
**Request Body:** No Request Body
**Response Body:**
```
[
  {
    "reservation_id": 0,
    "register_timestamp": "2021-10-16T14:15:59.446Z",
    "owner": {
      "name": "string",
      "surname": "string",
      "birth_date": "2021-10-16",
      "citizen_id": "string",
      "occupation": "string",
      "address": "string"
    }
  }
]
```
**Group that we test with:** Service Site


## Budget
### Estimate Require Asset

| Asset          | Cost per unit (THB) | Unit | Cost (THB) |
|----------------|---------------------|------|------------|
| **PC/LAPTOP**      | 30,000              | 7    | 210,000    |
| **Server (month)** | 15,000              | 1    | 15,000     |
| **Mobile**        | 20,000              | 7    | 140,000    |
| **Total**         |                     |      | 365,000    |

**Depreciation (2 Months Period):** 18,250 THB/MONTH
**Maintenance Fee:** 36,500 THB/MONTH

### Estimate Production Cost (For Dev Phase Only)

| Item                        | 1st month | 2nd month |
|-----------------------------|-----------|-----------|
| **Electricity (THB)**           | 2500      | 2500      |
| **Internet Bill (THB)**      | 1500      | 1500      |
| **Depreciation (THB)**          | 18,250    | 18,250    |
| **Maintenance (THB)**           | 36,500    | 36,500    |
| **Production Cost Total (THB)**| **58,750**    | **58,750**   |

