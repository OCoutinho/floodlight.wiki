# lbstats-monitors:

Improvements of the NBI:
- 1 pool 1 vip;
- 1 monitor 1 pool;
- return null if error, no more creating members with null vipId;
- monitors can still have poolId null and then associate it with a pool;
- set member weight returns json "string" with status ( 0 or -1); 

## User interface for LB management:
- CRUD vip, pool,member and monitors;
- LBPool statistics;
- Enable/disable health monitors, enable/disable statistics;
- Tables show vips,pools,members and monitors;
- Change member weight;
- ...

## TLS management:
- If traffic is for ports of TLS, no matter which destination VIP it is, it's
redirect to the TLS VIP;
- Other VIP redirection to TLS VIP by picking the TLS VIP in case of TLS request and swapping VIP destination address in order for the client to successfully receive the response;
- Enum TLS in LoadBalancer.java with all the default TLS ports;
- Test in mininet: turn off apache2 in terminal of OS: /etc/init.d/apache2 stop
see /etc/init.d/apache2 status in mininet xterm hosts, from links https://10.0.0.3;
- mininet hosts share the same configuration, server is set in /etc/apache2/sitesenable/default-ssl.conf;
- Test by using links with https://10.0.0.150 and https://10.0.0.200 and see wireshark getting to member of TLS VIP LBPool;

TODO: 2 TLS VIPS?? which is picked??

## SYSTEM EVALUATION:
NBI CORRECTNESS:
- TLS TEST ABOVE;
- WRR with WEIGHTS AND GRAPH of members picked;
- Statistics test case with graph;
- Health monitors??

LB PERFORMANCE:
- Performance vs another LB??
- Floodlight benchmark? before and after LB;
- 