# lbstats-monitors is the final  version of my project.
## BUGFIXES:
- LBMembers with the same address need to be in different pool in order for Statistics algorithm and Health monitors to work.
- Statistics algorithm improved, previously picked members list to make sure load is spread around other members. DUE TO PORTSTATS Message not having timestamp and switch does not directly message the BW, so it is estimated.  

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

## SYSTEM EVALUATION:
NBI CORRECTNESS:
- TLS TEST ABOVE;
- WRR with WEIGHTS AND GRAPH of members picked:
  iperf server on all the hosts (members of a pool), one iperf client sends 100 requests to them;
  members with different weights, see results and compare % of requests answered by a particular member;
  iperf-tcp.sh used to run 100 requests.

- Statistics test case with graph:
  iperf server on all the hosts of a pool, one or more iperf clients with different loads on the request;
  get results and see order of hosts picked and load at the time of the picking.
  IMPORTANT: Mention the portStatsCollector interval for collecting the bandwidth and that it can be set
  through the REST API.

- Health monitors:
  enable health_config.sh and statistics.sh;
  stop one of the links of the hosts under a pool;
  Print PoolMembersId to see that inactive member is not considered;
  see that the algorithm to pick members ignores it even tho it is supposed to be picked (STATISTICS POOL!). 

LB PERFORMANCE:
- Performance vs another LB??
- Floodlight benchmark? before and after LB;
- 
## STATISTICS MESSAGES Throughput:
- OFPMP_FLOW: REQUEST=124; REPLY= 164 Bytes.
  This multiplies by the number of Switches in the network.
- OF_MULTIPART_PORT_STATS: REQUEST=92, multiplied by the number of switches in the network.
  REPLY= Depends on the number of ports connected to the switch: 1=196; 2=308; 3=420; 4=532; 5=644; 6=756; 7=868; Bytes
- OF_MULTIPART_PORT_DESC: REQUEST= 84, multiplied by the number of switches in the network.
  REPLY= Depends on the number of ports connected to the switch: 1=148; 2=212; 3=276; 4=340; 5=404; 6=468; 7=532; Bytes
- FAZER FUNÇÕES PARA CADA MENSAGEM!
- Especular OF1.4 que é = OF1.5, e OF1.4 aprox. = OF1.3 :)