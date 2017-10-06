# Floodlight LB API 

% %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% VIPSS
\begin{itemize} 
\item \textbf{\huge VIPs}
\item \textbf{Operation}: \textbf{Create VIP}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/vips/ 
\item Success: Returns the created VIP, showing its attributes in \ac{JSON} format. 
\item Error Code: 400 (Bad Request).

The client can specify the following attributes in order to successfully create a VIP: 
\item id: A string identifying the VIP.
\item name: The name of the VIP.
\item protocol: The protocol for the pool associated with this VIP. Can be either \ac{TCP}, \ac{UDP}, \ac{ICMP} or \ac{TLS}.
\item address: The VIP \ac{IP} address to be publicly available to the clients.
\item port: The port associated with the VIP. 

\item \textbf{Operation}: \textbf{Update a VIP}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/vips/"vip\_id" 
\item Parameter: vip\_id - Identifier of the VIP.
\item Success: Returns the updated VIP, showing its attributes in \ac{JSON} format. 
\item Error Code: 400 (Bad Request).

The client can specify the following attributes in order to successfully update a VIP: 
\item id: A string identifying the VIP.
\item name: The name of the VIP.
\item protocol: The protocol for the pool associated with this VIP. Can be either \ac{TCP}, \ac{UDP}, \ac{ICMP} or \ac{TLS}.
\item address: The VIP \ac{IP} address to be publicly available to the clients.
\item port: The port associated with the VIP.

If these values are not specified, they will be filled with default values. However, if there is an error in the request, it will be responded with HTTP error message with code 400.

\item \textbf{Operation}: \textbf{Delete a VIP}.
\item HTTP Verb: DELETE.
\item URI: /quantum/v1.0/vips/"vip\_id" 
\item Parameter: vip\_id - Identifier of the VIP.
\item Success Code: 200 (Success)
\item Error Code: 404 (Not Found).

\item \textbf{Operation}: \textbf{Get a VIP}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/vips/"vip\_id" 
\item Parameter: vip\_id - Identifier of the VIP.
\item Success: Returns the VIP requested, showing its attributes in \ac{JSON} format. 
\item Error Code: None.

\item \textbf{Operation}: \textbf{Get list of VIPs}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/vips/ 
\item Success: Returns a list containing all the created VIPs, showing their attributes in \ac{JSON} format. 
\item Error Code: None.


\end{itemize}
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% POOLS

\begin{itemize} 
\item \textbf{\huge Pools}
\item \textbf{\Large Operation}: \textbf{\Large Create Pool}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/pools/ 
\item Success: Returns the created Pool, showing its attributes in \ac{JSON} format. 
\item Error Code: 400 (Bad Request).

The client can specify the following attributes in order to successfully create a Pool: 
\item id: A string identifying the Pool.
\item name: The name of the Pool.
\item protocol: The protocol for the pool associated with this VIP. Can be either \ac{TCP}, \ac{UDP}, \ac{ICMP} or \ac{TLS}.
\item vip\_id: The identifier of the VIP to be associated with this Pool.
\item lbMethod: The algorithm to be used to distribute traffic between the servers. Can be either WRR, RR or Statistics. 

\item \textbf{\Large Operation}: \textbf{\Large Update a Pool}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/pools/"pool\_id" 
\item Parameter: pool\_id - Identifier of the Pool.
\item Success: Returns the updated Pool, showing its attributes in \ac{JSON} format. 
\item Error Code: 400 (Bad Request).

The client can specify the following attributes in order to successfully update a Pool: 
\item id: A string identifying the Pool.
\item name: The name of the Pool.
\item protocol: The protocol for the pool associated with this VIP. Can be either \ac{TCP}, \ac{UDP}, \ac{ICMP} or \ac{TLS}.
\item vip\_id: The identifier of the VIP to be associated with this Pool.
\item lbMethod: The algorithm to be used to distribute traffic between the servers. Can be either WRR, RR or Statistics. 

If these values are not specified, they will be filled with default values. However, if there is an error in the request, it will be responded with HTTP error message with code 400.

\item \textbf{\Large Operation}: \textbf{\Large Delete a Pool}.
\item HTTP Verb: DELETE.
\item URI: /quantum/v1.0/pools/"pool\_id" 
\item Parameter: pool\_id - Identifier of the Pool.
\item Success Code: 200 (Success)
\item Error Code: 404 (Not Found).

\item \textbf{\Large Operation}: \textbf{\Large Get a Pool}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/pools/"pool\_id" 
\item Parameter: pool\_id - Identifier of the Pool.
\item Success: Returns the Pool requested, showing its attributes and members associated with it, in \ac{JSON} format. 
\item Error Code: None.

\item \textbf{\Large Operation}: \textbf{\Large Get list of Pools}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/pools/ 
\item Success: Returns a list containing all the created Pools, showing their attributes in \ac{JSON} format. 
\item Error Code: None.

\item \textbf{\Large Operation}: \textbf{\Large List Members by Pool}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/pools/"pool\_id"/members
\item Parameter: pool\_id - Identifier of the Pool.
\item Success: Returns a list containing all the Members ordered by Pools, showing their attributes in \ac{JSON} format. 
\item Error Code: None.

\item \textbf{\Large Operation}: \textbf{\Large Associate Monitor with a Pool}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/pools/"pool\_id"/health\_monitors
\item Parameter: pool\_id - Identifier of the Pool.
\item Success: Returns the updated Monitor, showing its attributes in \ac{JSON} format. 
\item Error Code: 400 (Bad Request).

The client can specify the following attributes in order to successfully update a Member: 
\item id: A string identifying the Monitor.
\item address: The \ac{IP} address of the Monitor.
\item type: The protocol used to query the members associated to the Pool being monitored by this element. Only \ac{ICMP} available. 

If the Pool identified by the pool\_id already has a monitor associated with, then it cannot have another monitor associated with it.

\item \textbf{\Large Operation}: \textbf{\Large Dissociate Monitor with a Pool}.
\item HTTP Verb: DELETE.
\item URI: /quantum/v1.0/pools/"pool\_id"/health\_monitors/"monitor\_id"
\item Parameters: pool\_id - Identifier of the Pool, monitor\_id - Identifier of the Monitor.
\item Success code: 200 (Success)
\item Error Code: 404 (Not Found).

\item \textbf{\Large Operation}: \textbf{\Large List Pools with Monitors}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/pools/"pool\_id"/health\_monitors/
\item Parameters: pool\_id - Identifier of the Pool.
\item Success: Returns a list with the Pools that are associated with a Monitor.
\item Error Code: None.

\item \textbf{\Large Operation}: \textbf{\Large List Pool Statistics}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/pools/"pool\_id"/stats
\item Parameters: pool\_id - Identifier of the Pool.
\item Success: Returns a list containing the transmitted and received bytes and the active flows, by the Pool identified by pool\_id.
\item Error Code: None.

\item \textbf{\Large Operation}: \textbf{\Large Prioritize a Member of a Pool}.
\item HTTP Verb: POST or PUT.
\item URI:/quantum/v1.0/pools/"pool\_id"/members/"member\_id" 
\item Parameter: pool\_id - Identifier of the Pool, member\_value - Identifier of the Member.
\item Success Code: 200 (Success)
\item Error Code: 404 (Not Found).
\item Description: Select a pool and a member, increase weight of a member from that pool, and adjust other members weight, in order to have a biased towards this member, increasing its chances to be selected by the \ac{WRR} algorithm.


\end{itemize}

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% MEMBERS

\begin{itemize} 
\item \textbf{\huge Members}
\item \textbf{\Large Operation}: \textbf{\Large Create Member}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/members/ 
\item Success: Returns the created Member, showing its attributes in \ac{JSON} format. 
\item Error Code: 400 (Bad Request).

The client can specify the following attributes in order to successfully create a Pool: 
\item id: A string identifying the Member.
\item address: The name of the Member.
\item port: The switch port of this service.
\item pool\_id: The identifier of the Pool to be associated with this Member. 

\item \textbf{\Large Operation}: \textbf{\Large Update a Member}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/members/"member\_id" 
\item Parameter: member\_id - Identifier of the Member.
\item Success: Returns the updated Member, showing its attributes in \ac{JSON} format. 
\item Error Code: 400 (Bad Request).

The client can specify the following attributes in order to successfully update a Member: 
\item id: A string identifying the Member.
\item address: The name of the Member.
\item port: The switch port of this service.
\item pool\_id: The identifier of the Pool to be associated with this Member.  

If the Pool identified by the pool\_id does not exist, the member is not created and an error is sent to the client.

\item \textbf{\Large Operation}: \textbf{\Large Set Member Weight}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/members/"member\_id"/"weight\_value" 
\item Parameter: member\_id - Identifier of the Member, weight\_value - Integer value between 1 and 10.
\item Success Code: 200 (Success)
\item Error Code: 404 (Not Found)

\item \textbf{\Large Operation}: \textbf{\Large Delete a Member}.
\item HTTP Verb: DELETE.
\item URI: /quantum/v1.0/members/"member\_id" 
\item Parameter: member\_id - Identifier of the Member.
\item Success Code: 200 (Success)
\item Error Code: 404 (Not Found).

\item \textbf{\Large Operation}: \textbf{\Large Get a Member}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/members/"member\_id" 
\item Parameter: member\_id - Identifier of the Member.
\item Success: Returns the Member requested, showing its attributes, in \ac{JSON} format. 
\item Error Code: None.

\item \textbf{\Large Operation}: \textbf{\Large Get list of Members}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/members/ 
\item Success: Returns a list containing all the created Members, showing their attributes, in \ac{JSON} format. 
\item Error Code: None.


\end{itemize}


%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% MONITORS

\begin{itemize} 
\item \textbf{\huge Monitors}
\item \textbf{\Large Operation}: \textbf{\Large Enable/Disable Monitors}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/health\_monitors/"status"
\item Parameter: status - "Enable" or "Disable", according to the intentions of the user.
\item Success: 200 (Success)
\item Error Code: 403 (Forbidden). If it is not possible to cancel the monitoring, then an error is sent to the client. % !!

\item \textbf{\Large Operation}: \textbf{\Large Change Period of Monitors}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/health\_monitors/monitors/"period"
\item Parameter: period - Integer that represents the seconds that Monitors have to wait between querying the Members.
\item Success: 200 (Success)
\item Error Code: 400 (Bad Request). If the parameter "period" is badly formatted. 


\item \textbf{\Large Operation}: \textbf{\Large Create Monitor}.
\item HTTP Verb: POST or PUT.
\item URI: /quantum/v1.0/health\_monitors/ 
\item Success: Returns the created Monitor, showing its attributes in \ac{JSON} format. 
\item Error Code: 400 (Bad Request).

The client can specify the following attributes in order to successfully create a Monitor: 
\item id: A string identifying the Monitor.
\item address: The \ac{IP} address of the Monitor.
\item type: The protocol used to query the mMmbers associated to the Pool being monitored by this element. Only \ac{ICMP} available.

\item \textbf{\Large Operation}: \textbf{\Large Delete a Monitor}.
\item HTTP Verb: DELETE.
\item URI: /quantum/v1.0/health\_monitors/"monitor\_id" 
\item Parameter: monitor\_id - Identifier of the Monitor.
\item Success Code: 200 (Success)
\item Error Code: 404 (Not Found).

\item \textbf{\Large Operation}: \textbf{\Large Get a Monitor}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/health\_monitors/"monitor\_id" 
\item Parameter: monitor\_id - Identifier of the Monitor.
\item Success: Returns the Monitor requested, showing its attributes, in \ac{JSON} format. 
\item Error Code: None.

\item \textbf{\Large Operation}: \textbf{\Large Get list of Monitors}.
\item HTTP Verb: GET.
\item URI: /quantum/v1.0/health\_monitors/ 
\item Success: Returns a list containing all the created Monitors, showing their attributes, in \ac{JSON} format. 
\item Error Code: None.


\end{itemize}