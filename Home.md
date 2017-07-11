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
- TODO!! type of pool TLS, incoming traffic TLS is redirected to that pool;
