# Introduction
Managing separate Cassandra database for config and analytics DB's

    Assumptions:
    s1, s2, s3 -- Existing nodes playing config/analytics/database roles
    s4, s5, s6 -- New nodes indented to play analytics and database roles.

## 1. Installation
1.1 Install 3 new servers with base OS same s4, s5, s6

1.2 Install database and analytics packages in new servers

        fab install_database_node:<user@s4>,<user@s5>,<user@s6>
        fab install_collector_node:<user@s4>,<user@s5>,<user@s6>

## 2. Provision
2.1 Provision database services in new servers

        fab setup_database_node:<user@s4>,<user@s5>,<user@s6>

2.2 Add new database nodes in the config DB

        fab prov_database_node:<user@s4>,<user@s5>,<user@s6>

2.3 Provision analytics services in new servers

        fab setup_collector_node:<user@s4>,<user@s5>,<user@s6>

2.4 Add new analytics nodes in the config DB

        fab prov_analytics_node:<user@s4>,<user@s5>,<user@s6>

## 3. Set haproxy collector backend server ip's to new nodes and restart haproxy service

        fab fixup_restart_haproxy_in_collector

## 4. Restart contrail services
4.1 Restart contrail config services, including neutron service

        fab restart_cfgm

4.3 Restart contrail webui services

        fab restart_webui

## 5. Stop analytics services in old analytics  nodes

        fab stop_collector_node:<user@s1>,<user@s2>,<user@s3>

## 6. Remove old nodes information from the config DB
6.1 Remove old database nodes from the config DB

        fab prov_database_node:<user@s1>,<user@s2>,<user@s3>,oper=del

6.2 Remove old analytics nodes from the config DB

        fab prov_analytics_node:<user@s1>,<user@s2>,<user@s3>,oper=del

## Conclusion
After executing the above steps, the config services will use the existing Cassandra provisioned in servers (s1, s2, s3)
and analytics service will use the Cassandra provisioned in the new servers( s4, s5, s6)