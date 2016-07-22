# Introduction
Managing separate Cassandra database for config and analytics DB's

    Assumptions:
    s1, s2, s3 -- Existing nodes playing config/analytics/database roles
    s4, s5, s6 -- New nodes indented to play analytics and database roles.

## 1. Installation
1.1 Install 3 new servers with base OS same s4, s5, s6

1.2 Install analytics and database packages on the 3 new servers s4,5,6

        fab install_database_node:<user@s4>,<user@s5>,<user@s6>
        fab install_analytics_node:<user@s4>,<user@s5>,<user@s6>

## 2. Stop services in old set of nodes
2.1 Stop supervisor-analytics in old analytics nodes

        fab stop_collector_node:<user@s1>,<user@s2>,<user@s3>
