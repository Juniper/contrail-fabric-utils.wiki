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

2.2 Add new database nodes to the database

        fab prov_database_node:<user@s4>,<user@s5>,<user@s6>

2.3 Provision analytics services in new servers

        fab setup_collector_node:<user@s4>,<user@s5>,<user@s6>

2.4 Add new analytics nodes to the database

        fab prov_analytics_node:<user@s4>,<user@s5>,<user@s6>

## 2. Stop services in old set of nodes
2.1 Stop supervisor-analytics in old analytics nodes

        fab stop_collector_node:<user@s1>,<user@s2>,<user@s3>