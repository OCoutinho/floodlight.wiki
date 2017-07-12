lbstats-monitors:

Improvements of the NBI:
- 1 pool 1 vip;
- 1 monitor 1 pool;
- return null if error, no more creating members with null vipId;
- monitors can still have poolId null and then associate it with a pool;
- set member weight returns json "string" with status ( 0 or -1); 

User interface for LB management:
- CRUD vip, pool,member and monitors;
- LBPool statistics;
- Enable/disable health monitors, enable/disable statistics;
- Tables show vips,pools,members and monitors;
- Change member weight;
- ...

TLS management:
- If traffic is for ports of TLS, no matter which destination VIP it is, it's
redirect to the TLS VIP;
- Enum TLS in LoadBalancer.java with all the default TLS ports;
- Test in mininet: turn off apache2 in terminal of OS: /etc/init.d/apache2 stop
see /etc/init.d/apache2 status in mininet xterm hosts, from links https://10.0.0.3;
- mininet hosts share the same configuration, server is set in /etc/apache2/sitesenable/default-ssl.conf;

