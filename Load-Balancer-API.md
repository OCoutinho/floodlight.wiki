## Summary of the API operations can be found [here](https://imgur.com/a/DnT5D).
***

## Introduction
This API is used to manage the load balancer in the Floodlight controller. The operations here described are available in this repository and are pending approval to be integrated in the official Floodlight git repository.  
***
## Overview
The operations are organised by the entity that will be accessed. To further comprehend the API, a user should be familiar with the load balancing principles. Most operations do not require any headers. 

In order to send HTTPS requests to the API, a user needs to be whitelisted in the Floodlight controller. For more information regarding this operation, follow the Floodlight Documentation [here](https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/pages/5636115/OpenFlow+and+REST+API+Security+Configuration).
***
## Authentication
It is not necessary to authenticate with the API. 
***
## Error Codes
The error codes sent by this API are the following: 400 (Bad Request) , 404 (Not Found), 415 (Unsupported Media Type) and 409 (Conflict).
When an error occurs with the Floodlight controller, then error codes 5XX may be sent to the client.

***
## VIPs
## Operation: Create VIP
* HTTP Verb:  **POST** or **PUT**.
* URI: /quantum/v1.0/vips/ 
* Success: Returns the created VIP, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully create a VIP: 
* id: A string identifying the VIP.
* name: The name of the VIP.
* protocol: The protocol for the pool associated with this VIP. Can be either TCP, UDP, ICMP or TLS.
* address: The VIP IP address to be publicly available to the clients.
* port: The port associated with the VIP. 

### Example Request:
`curl -X POST -d '{"id":"1","name":"vip1","protocol":"tls","address":"10.0.0.100","port":"23"}' http://localhost:8080/quantum/v1.0/vips/`

### Example Response:
`{
    "name": "vip1",
    "id": "1",
    "address": "10.0.0.100",
    "protocol": "56",
    "port": "23"
}`
***

## Operation: Update a VIP.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/vips/"vip_id" 
* Parameter: vip_id - Identifier of the VIP.
* Success: Returns the updated VIP, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully update a VIP: 
* id: A string identifying the VIP.
* name: The name of the VIP.
* protocol: The protocol for the pool associated with this VIP. Can be either TCP, UDP, ICMP or TLS.
* address: The VIP IP address to be publicly available to the clients.
* port: The port associated with the VIP.

### Example Request:
`curl -X POST -d '{"id":"1","name":"vip1","protocol":"tcp","address":"10.0.0.110","port":"22"}' http://localhost:8080/quantum/v1.0/vips/`


### Example Response:
`{
    "name": "vip1",
    "id": "1",
    "address": "10.0.0.110",
    "protocol": "56",
    "port": "22"
}`
***

### If these values are not specified, they will be filled with default values. However, if there is an error in the request, it will be responded with HTTP error message with code 400.

***

## Operation: Delete a VIP.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/vips/"vip_id"/ 
* Parameter: vip_id - Identifier of the VIP.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).

### Example Request:
`curl -X DELETE http://localhost:8080/quantum/v1.0/vips/1/`


### Example Response:
`{
    "code": 200,
    "description": "The request has succeeded",
    "reasonPhrase": "OK",
    "throwable": {
        "cause": null,
        "stackTrace": ABRV...,
        "status": {
            "code": 200,
            "description": "The request has succeeded",
            "reasonPhrase": "OK",
            "throwable": null,
            "uri": "http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1",
            "globalError": false,
            "redirection": false,
            "recoverableError": false,
            "success": true,
            "informational": false,
            "serverError": false,
            "connectorError": false,
            "clientError": false,
            "error": false
        },
        "message": "OK",
        "localizedMessage": "OK",
        "suppressed": []
    },
    "uri": "http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1",
    "globalError": false,
    "redirection": false,
    "recoverableError": false,
    "success": true,
    "informational": false,
    "serverError": false,
    "connectorError": false,
    "clientError": false,
    "error": false
}`

***

## Operation: Get a VIP.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/vips/"vip_id"/ 
* Parameter: vip_id - Identifier of the VIP.
* Success: Returns the VIP requested, showing its attributes in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/vips/2/`

### Example Response:
`{[
    {
        "name": "vip2",
        "id": "2",
        "address": "10.0.0.150",
        "protocol": "6",
        "port": "100"
    }
]`

***

## Operation: Get list of VIPs.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/vips/ 
* Success: Returns a list containing all the created VIPs, showing their attributes in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/vips/`

### Example Response:
`{
    "status": "ok"
}`

***

## Pools
## Operation: Create Pool.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/pools/ 
* Success: Returns the created Pool, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully create a Pool: 
* id: A string identifying the Pool.
* name: The name of the Pool.
* protocol: The protocol for the pool associated with this VIP. Can be either TCP, UDP, ICMP or TLS.
* vip_id: The identifier of the VIP to be associated with this Pool.
* lb_method: The algorithm to be used to distribute traffic between the servers. Can be either WRR, RR or Statistics.

### Example Request:
`curl -X POST -d '{"id":"1","name":"pool1","protocol":"icmp","lb_method":"RR","vip_id":"1"}' http://localhost:8080/quantum/v1.0/pools/`

### Example Response:
`{
    "id": "1",
    "name": pool1,
    "vipId": 1,
    "lbMethod": "0"
}` 

***

## Operation: Update a Pool.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/pools/"pool_id" 
* Parameter: pool_id - Identifier of the Pool.
* Success: Returns the updated Pool, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully update a Pool: 
* id: A string identifying the Pool.
* name: The name of the Pool.
* protocol: The protocol for the pool associated with this VIP. Can be either TCP, UDP, ICMP or TLS.
* vip\_id: The identifier of the VIP to be associated with this Pool.
* lb_method: The algorithm to be used to distribute traffic between the servers. Can be either WRR, RR or Statistics. 

### Example Request:
`curl -X POST -d '{"id":"1","name":"pool1","protocol":"icmp","lb_method":"Statistics","vip_id":"2"}' http://localhost:8080/quantum/v1.0/pools/`

### Example Response:
`{
    "id": "1",
    "name": pool1,
    "vipId": 2,
    "lbMethod": "1"
}`

### If these values are not specified, they will be filled with default values. However, if there is an error in the request, it will be responded with HTTP error message with code 400.

***

## Operation: Delete a Pool.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/pools/"pool_id"/ 
* Parameter: pool_id - Identifier of the Pool.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).

### Example Request:
`curl -X DELETE http://localhost:8080/quantum/v1.0/pools/1/`

### Example Response:
`{
    "code": 200,
    "description": "The request has succeeded",
    "reasonPhrase": "OK",
    "throwable": {
        "cause": null,
        "stackTrace": ABR...,
         "status": {
            "code": 200,
            "description": "The request has succeeded",
            "reasonPhrase": "OK",
            "throwable": null,
            "uri": "http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1",
            "globalError": false,
            "redirection": false,
            "recoverableError": false,
            "success": true,
            "informational": false,
            "serverError": false,
            "connectorError": false,
            "clientError": false,
            "error": false
        },
        "message": "OK",
        "localizedMessage": "OK",
        "suppressed": []
    },
    "uri": "http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1",
    "globalError": false,
    "redirection": false,
    "recoverableError": false,
    "success": true,
    "informational": false,
    "serverError": false,
    "connectorError": false,
    "clientError": false,
    "error": false
}
`

***

## Operation: Get a Pool.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/"pool_id"/ 
* Parameter: pool_id - Identifier of the Pool.
* Success: Returns the Pool requested, showing its attributes and members associated with it, in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/pools/2/`

### Example Response:
`[
    {
        "id": "2",
        "name": "pool2",
        "vipId": "2",
        "lbMethod": "3",
        "poolMembers": "4"
    }
]`

***

## Operation: Get list of Pools.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/ 
* Success: Returns a list containing all the created Pools, showing their attributes in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/pools/`

### Example Response:
`[
    {
        "id": "2",
        "name": "pool2",
        "vipId": "2",
        "lbMethod": "3",
        "poolMembers": "4"
    },
    {
        "id": "3",
        "name": "pool3",
        "vipId": "3",
        "lbMethod": "0",
        "poolMembers": "6"
    }
]`

***

## Operation: List Members by Pool.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/"pool_id"/members/
* Parameter: pool_id - Identifier of the Pool.
* Success: Returns a list containing all the Members ordered by Pools, showing their attributes in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/pools/1/members/`

### Example Response:
`[
    {
        "id": "3",
        "address": "10.0.0.7",
        "port": "100",
        "poolId": "2",
        "vipId": "2",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "4",
        "address": "10.0.0.4",
        "port": "100",
        "poolId": "2",
        "vipId": "2",
        "weight": "1",
        "status": "0"
    }
]`

***

## Operation: Associate Monitor with a Pool.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/pools/"pool_id"/health_monitors/
* Parameter: pool_id - Identifier of the Pool.
* Success: Returns the updated Monitor, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully update a Member: 
* id: A string identifying the Monitor.
* address: The IP address of the Monitor.
* type: The protocol used to query the members associated to the Pool being monitored by this element. Only ICMP available.

### Example Request:
`curl -X POST -d '{"id":"2","address":"10.0.0.20","name":"monitor2","type":"icmp"}' http://localhost:8080/quantum/v1.0/pools/3/health_monitors/`

### Example Response:
`[
    {
        "id": "2",
        "address": "10.0.0.20",
        "name": "monitor2",
        "type": "1",
        "poolId": "3"
    }
]` 

### If the Pool identified by the pool_id already has a monitor associated with, then it cannot have another monitor associated with it.

***

## Operation: Dissociate Monitor with a Pool.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/pools/"pool_id"/health\_monitors/"monitor_id"/
* Parameters: pool_id - Identifier of the Pool, monitor_id - Identifier of the Monitor.
* Success code: 200 (Success)
* Error Code: 404 (Not Found).

### Example Request:
`curl -X DELETE http://localhost:8080/quantum/v1.0/pools/3/health_monitors/1/`

### Example Response:
`{
    "status": "ok"
}`

***

## Operation: List Pools with Monitors.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/"pool_id"/health_monitors/
* Parameters: pool_id - Identifier of the Pool.
* Success: Returns a list with the Pools that are associated with a Monitor.
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/pools/1/health_monitors/`

### Example Response:
`[
    {
        "id": "1",
        "name": "pool1",
        "vipId": "1",
        "lbMethod": "3",
        "poolMembers": "3"
    },
    {
        "id": "3",
        "name": "pool3",
        "vipId": "3",
        "lbMethod": "0",
        "poolMembers": "6"
    }
]`

***

## Operation: List Pool Statistics.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/"pool_id"/stats/
* Parameters: pool_id - Identifier of the Pool.
* Success: Returns a list containing the transmitted and received bytes and the active flows, by the Pool identified by pool_id.
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/pools/2/stats/`

### Example Response:
`{
    "Bytes In": "11212",
    "Bytes Out": "21738",
    "Active Flows": "64"
}`
***

## Operation: Prioritize a Member of a Pool.
* HTTP Verb: **POST** or **PUT**.
* URI:/quantum/v1.0/pools/"pool_id"/members/"member_id"/ 
* Parameter: pool_id - Identifier of the Pool, member_id - Identifier of the Member.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).
* Description: Select a pool and a member, increase weight of a member from that pool, and adjust other members weight, in order to have a biased towards this member, increasing its chances to be selected by the WRR algorithm.

### Example Request:
`curl -X POST http://localhost:8080/quantum/v1.0/pools/1/members/1/`

### Example Response:
`[
    {
        "id": "1",
        "address": "10.0.0.3",
        "port": "8",
        "poolId": "1",
        "vipId": "1",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "8",
        "address": "10.0.0.6",
        "port": "8",
        "poolId": "1",
        "vipId": "1",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "2",
        "address": "10.0.0.4",
        "port": "8",
        "poolId": "1",
        "vipId": "1",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "7",
        "address": "10.0.0.5",
        "port": "8",
        "poolId": "1",
        "vipId": "1",
        "weight": "1",
        "status": "0"
    }
]`
***

## Members
## Operation: Create Member.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/members/ 
* Success: Returns the created Member, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully create a Pool: 
* id: A string identifying the Member.
* address: The name of the Member.
* port: The switch port of this service.
* pool_id: The identifier of the Pool to be associated with this Member. 

### Example Request:
`curl -X POST -d '{"id":"7","address":"10.0.0.5","port":"8","pool_id":"1"}' http://localhost:8080/quantum/v1.0/members/`

### Example Response:
`{
    "id": "7",
    "address": "10.0.0.5",
    "port": "8",
    "poolId": "1",
    "vipId": null,
    "weight": "1",
    "status": "0"
}`
***

## Operation:  Update a Member.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/members/"member_id" 
* Parameter: member_id - Identifier of the Member.
* Success: Returns the updated Member, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully update a Member: 
* id: A string identifying the Member.
* address: The name of the Member.
* port: The switch port of this service.
* pool_id: The identifier of the Pool to be associated with this Member.  

### Example Request:
`curl -X POST -d '{"id":"7","address":"10.0.0.5","port":"22","pool_id":"1","weight":"6"}' http://localhost:8080/quantum/v1.0/members/`

### Example Response:
`{
    "id": "7",
    "address": "10.0.0.5",
    "port": "22",
    "poolId": "1",
    "vipId": null,
    "weight": "6",
    "status": "0"
}`

### If the Pool identified by the pool_id does not exist, the member is not created and an error is sent to the client.

***

## Operation: Set Member Weight.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/members/"member_id"/"weight_value"/ 
* Parameter: member_id - Identifier of the Member, weight_value - Integer value between 1 and 10.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found), 415 (Unsupported Media Type)

### Example Request:
`curl -X POST http://localhost:8080/quantum/v1.0/members/1/7/`

### Example Response:
`{
    "status": "ok"
}`
***

## Operation: Delete a Member.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/members/"member_id"/ 
* Parameter: member_id - Identifier of the Member.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).

### Example Request:
`curl -X DELETE http://localhost:8080/quantum/v1.0/members/3/`


### Example Response:
`{
    "code": 200,
    "description": "The request has succeeded",
    "reasonPhrase": "OK",
    "throwable": {
        "cause": null,
        "stackTrace": ABRV..,
        "status": {
            "code": 200,
            "description": "The request has succeeded",
            "reasonPhrase": "OK",
            "throwable": null,
            "uri": "http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1",
            "globalError": false,
            "redirection": false,
            "recoverableError": false,
            "success": true,
            "informational": false,
            "serverError": false,
            "connectorError": false,
            "clientError": false,
            "error": false
        },
        "message": "OK",
        "localizedMessage": "OK",
        "suppressed": []
    },
    "uri": "http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1",
    "globalError": false,
    "redirection": false,
    "recoverableError": false,
    "success": true,
    "informational": false,
    "serverError": false,
    "connectorError": false,
    "clientError": false,
    "error": false
}`

***

## Operation: Get a Member.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/members/"member_id"/ 
* Parameter: member_id - Identifier of the Member.
* Success: Returns the Member requested, showing its attributes, in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/members/3/`

### Example Response:
`[
    {
        "id": "3",
        "address": "10.0.0.7",
        "port": "100",
        "poolId": "2",
        "vipId": "2",
        "weight": "1",
        "status": "0"
    }
]`
***

## Operation: Get list of Members.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/members/ 
* Success: Returns a list containing all the created Members, showing their attributes, in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/members/`

### Example Response:
`[
    {
        "id": "1",
        "address": "10.0.0.3",
        "port": "8",
        "poolId": "1",
        "vipId": "1",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "2",
        "address": "10.0.0.4",
        "port": "8",
        "poolId": "1",
        "vipId": "1",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "3",
        "address": "10.0.0.7",
        "port": "100",
        "poolId": "2",
        "vipId": "2",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "4",
        "address": "10.0.0.4",
        "port": "100",
        "poolId": "2",
        "vipId": "2",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "5",
        "address": "10.0.0.8",
        "port": "200",
        "poolId": "3",
        "vipId": "3",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "6",
        "address": "10.0.0.4",
        "port": "200",
        "poolId": "3",
        "vipId": "3",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "7",
        "address": "10.0.0.5",
        "port": "8",
        "poolId": "1",
        "vipId": "1",
        "weight": "1",
        "status": "0"
    },
    {
        "id": "8",
        "address": "10.0.0.6",
        "port": "8",
        "poolId": "1",
        "vipId": "1",
        "weight": "1",
        "status": "0"
    }
]`
***

## Monitors
## Operation: Enable/Disable Monitors.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/health_monitors/all/"status"/
* Parameter: status - "Enable" or "Disable", according to the intentions of the user.
* Success: 200 (Success)
* Error Code: 409 (Conflict). If it is not possible to cancel or start monitoring, then an error is sent to the client.

### Example Request:
`curl -X POST http://localhost:8080/quantum/v1.0/health_monitors/all/enable/`

### Example Response:
`{
    "health monitors": "enabled"
}`

***
## Operation: Get Period of Monitors.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/health_monitors/monitors/period/
* Success: 200 (Success)
* Error Code: 400 (Bad Request). If the parameter "period" is badly formatted. 

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/health_monitors/monitors/period/`

### Example Response:
`{
    "status": "Monitors' period is 10 seconds"
}`
***


***

## Operation: Change Period of Monitors.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/health_monitors/monitors/"period"/
* Parameter: period - Integer that represents the seconds that Monitors have to wait between querying the Members.
* Success: 200 (Success)
* Error Code: 400 (Bad Request). If the parameter "period" is badly formatted. 

### Example Request:
`curl -X POST http://localhost:8080/quantum/v1.0/health_monitors/monitors/13/`

### Example Response:
`{
    "status": "Monitors period changed to 13"
}`
***

## Operation: Create Monitor.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/health_monitors/ 
* Success: Returns the created Monitor, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully create a Monitor: 
* id: A string identifying the Monitor.
* address: The IP address of the Monitor.
* type: The protocol used to query the members associated to the Pool being monitored by this element. Only ICMP available.

### Example Request:
`curl -X POST -d '{"id":"1","address":"10.0.0.10","name":"monitor1","type":"icmp"}' http://localhost:8080/quantum/v1.0/health_monitors/`

### Example Response:
`{
    "id": "1",
    "address": "10.0.0.10",
    "name": "monitor1",
    "type": "1",
    "poolId": null
}`
***

## Operation: Delete a Monitor.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/health_monitors/"monitor_id"/
* Parameter: monitor_id - Identifier of the Monitor.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).

### Example Request:
`curl -X DELETE http://localhost:8080/quantum/v1.0/health_monitors/1/`

### Example Response:
`{
    "code": 200,
    "description": "The request has succeeded",
    "reasonPhrase": "OK",
    "throwable": {
        "cause": null,
        "stackTrace": ABRV...,
        "status": {
            "code": 200,
            "description": "The request has succeeded",
            "reasonPhrase": "OK",
            "throwable": null,
            "uri": "http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1",
            "globalError": false,
            "redirection": false,
            "recoverableError": false,
            "informational": false,
            "success": true,
            "serverError": false,
            "connectorError": false,
            "clientError": false,
            "error": false
        },
        "message": "OK",
        "localizedMessage": "OK",
        "suppressed": []
    },
    "uri": "http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1",
    "globalError": false,
    "redirection": false,
    "recoverableError": false,
    "informational": false,
    "success": true,
    "serverError": false,
    "connectorError": false,
    "clientError": false,
    "error": false
}`
***

## Operation: Get a Monitor.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/health_monitors/"monitor_id"/ 
* Parameter: monitor_id - Identifier of the Monitor.
* Success: Returns the Monitor requested, showing its attributes, in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/health_monitors/1/`

### Example Response:
`[
    {
        "id": "1",
        "address": "10.0.0.10",
        "name": "monitor1",
        "type": "1",
        "poolId": 1
    }
]`
***

## Operation: Get list of Monitors.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/health_monitors/ 
* Success: Returns a list containing all the created Monitors, showing their attributes, in JSON format. 
* Error Code: None.

### Example Request:
`curl -X GET http://localhost:8080/quantum/v1.0/health_monitors/`

### Example Response:
`[
    {
        "id": "1",
        "address": "10.0.0.10",
        "name": "monitor1",
        "type": "1",
        "poolId": null
    },
    {
        "id": "2",
        "address": "10.0.0.20",
        "name": "monitor2",
        "type": "1",
        "poolId": "1"
    },
    {
        "id": "3",
        "address": "10.0.0.30",
        "name": "monitor3",
        "type": "1",
        "poolId": "2"
    },
    {
        "id": "4",
        "address": "10.0.0.40",
        "name": "monitor4",
        "type": "1",
        "poolId": "3"
    }
]`

***

## Operation: Clear All Instances of Vips,Pools, Members and Monitors.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/clear/ 
* Success: 200 (Success)
* Error Code: 400 (Bad Request). 

### Example Request:
`curl -X POST http://localhost:8080/quantum/v1.0/clear/`

### Example Response:
`{"Load Balancer instances ":"{\"status\" : \"All Vips, Pools, Members and Monitors have been deleted \"}`

***