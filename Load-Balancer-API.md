## Summary of the API operations can be found [here](https://imgur.com/a/DnT5D).
***

## Introduction
This API is used to manage the load balancer in the Floodlight controller. The operations here described are available in this repository and are pending approval to be integrated in the official Floodlight git repository.  
***
## Overview
The operations are organised by the entity that will be accessed. To further comprehend the API, a user should be familiar with the load balancing principles.  

In order to send HTTPS requests to the API, a user needs to be whitelisted in the Floodlight controller. For more information regarding this operation, follow the Floodlight Documentation [here](https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/pages/5636115/OpenFlow+and+REST+API+Security+Configuration).
***
## Authentication
It is not necessary to authenticate with the API. 
***
## Error Codes
The error codes sent by this API are the following: 400 (Bad Request) , 404 (Not Found) and 409 (Conflict).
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

### If these values are not specified, they will be filled with default values. However, if there is an error in the request, it will be responded with HTTP error message with code 400.

***

## Operation: Delete a VIP.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/vips/"vip_id" 
* Parameter: vip_id - Identifier of the VIP.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).

***

## Operation: Get a VIP.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/vips/"vip_id" 
* Parameter: vip_id - Identifier of the VIP.
* Success: Returns the VIP requested, showing its attributes in JSON format. 
* Error Code: None.

***

## Operation: Get list of VIPs.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/vips/ 
* Success: Returns a list containing all the created VIPs, showing their attributes in JSON format. 
* Error Code: None.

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
* lbMethod: The algorithm to be used to distribute traffic between the servers. Can be either WRR, RR or Statistics. 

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
* lbMethod: The algorithm to be used to distribute traffic between the servers. Can be either WRR, RR or Statistics. 

### If these values are not specified, they will be filled with default values. However, if there is an error in the request, it will be responded with HTTP error message with code 400.

***

## Operation: Delete a Pool.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/pools/"pool_id" 
* Parameter: pool_id - Identifier of the Pool.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).

***

## Operation: Get a Pool.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/"pool_id" 
* Parameter: pool_id - Identifier of the Pool.
* Success: Returns the Pool requested, showing its attributes and members associated with it, in JSON format. 
* Error Code: None.

***

## Operation: Get list of Pools.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/ 
* Success: Returns a list containing all the created Pools, showing their attributes in JSON format. 
* Error Code: None.

***

## Operation: List Members by Pool.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/"pool_id"/members
* Parameter: pool_id - Identifier of the Pool.
* Success: Returns a list containing all the Members ordered by Pools, showing their attributes in JSON format. 
* Error Code: None.

***

## Operation: Associate Monitor with a Pool.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/pools/"pool_id"/health_monitors
* Parameter: pool_id - Identifier of the Pool.
* Success: Returns the updated Monitor, showing its attributes in JSON format. 
* Error Code: 400 (Bad Request).

### The client can specify the following attributes in order to successfully update a Member: 
* id: A string identifying the Monitor.
* address: The IP address of the Monitor.
* type: The protocol used to query the members associated to the Pool being monitored by this element. Only ICMP available. 

### If the Pool identified by the pool_id already has a monitor associated with, then it cannot have another monitor associated with it.

***

## Operation: Dissociate Monitor with a Pool.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/pools/"pool_id"/health\_monitors/"monitor_id"
* Parameters: pool_id - Identifier of the Pool, monitor_id - Identifier of the Monitor.
* Success code: 200 (Success)
* Error Code: 404 (Not Found).

***

## Operation: List Pools with Monitors.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/"pool_id"/health_monitors/
* Parameters: pool_id - Identifier of the Pool.
* Success: Returns a list with the Pools that are associated with a Monitor.
* Error Code: None.

***

## Operation: List Pool Statistics.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/pools/"pool_id"/stats
* Parameters: pool_id - Identifier of the Pool.
* Success: Returns a list containing the transmitted and received bytes and the active flows, by the Pool identified by pool_id.
* Error Code: None.

***

## Operation: Prioritize a Member of a Pool.
* HTTP Verb: **POST** or **PUT**.
* URI:/quantum/v1.0/pools/"pool_id"/members/"member_id" 
* Parameter: pool_id - Identifier of the Pool, member_id - Identifier of the Member.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).
* Description: Select a pool and a member, increase weight of a member from that pool, and adjust other members weight, in order to have a biased towards this member, increasing its chances to be selected by the WRR algorithm.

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

### If the Pool identified by the pool_id does not exist, the member is not created and an error is sent to the client.

***

## Operation: Set Member Weight.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/members/"member_id"/"weight_value" 
* Parameter: member_id - Identifier of the Member, weight_value - Integer value between 1 and 10.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found)

***

## Operation: Delete a Member.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/members/"member_id" 
* Parameter: member_id - Identifier of the Member.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).

***

## Operation: Get a Member.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/members/"member_id" 
* Parameter: member_id - Identifier of the Member.
* Success: Returns the Member requested, showing its attributes, in JSON format. 
* Error Code: None.

***

## Operation: Get list of Members.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/members/ 
* Success: Returns a list containing all the created Members, showing their attributes, in JSON format. 
* Error Code: None.

***

## Monitors
## Operation: Enable/Disable Monitors.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/health_monitors/"status"
* Parameter: status - "Enable" or "Disable", according to the intentions of the user.
* Success: 200 (Success)
* Error Code: 409 (Conflict). If it is not possible to cancel or start monitoring, then an error is sent to the client.

***

## Operation: Change Period of Monitors.
* HTTP Verb: **POST** or **PUT**.
* URI: /quantum/v1.0/health_monitors/monitors/"period"
* Parameter: period - Integer that represents the seconds that Monitors have to wait between querying the Members.
* Success: 200 (Success)
* Error Code: 400 (Bad Request). If the parameter "period" is badly formatted. 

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

***

## Operation: Delete a Monitor.
* HTTP Verb: **DELETE**.
* URI: /quantum/v1.0/health_monitors/"monitor_id" 
* Parameter: monitor_id - Identifier of the Monitor.
* Success Code: 200 (Success)
* Error Code: 404 (Not Found).

***

## Operation: Get a Monitor.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/health_monitors/"monitor_id" 
* Parameter: monitor_id - Identifier of the Monitor.
* Success: Returns the Monitor requested, showing its attributes, in JSON format. 
* Error Code: None.

***

## Operation: Get list of Monitors.
* HTTP Verb: **GET**.
* URI: /quantum/v1.0/health_monitors/ 
* Success: Returns a list containing all the created Monitors, showing their attributes, in JSON format. 
* Error Code: None.
***