# Introduction
Managing separate Cassandra database for config and analytics DB's


## Installation
* Install 3 new servers with base OS same s4, s5, s6
* Install analytics and database packages on the 3 new servers s4,5,6

        fab install_database_node:<user@s4>,<user@s5>,<user@s6>
        fab install_analytics_node:<user@s4>,<user@s5>,<user@s6>

## Stop services in old set of nodes
* Stop supervisor-analytics in old analytics nodes

        fab stop_collector_node:<user@s1>,<user@s2>,<user@s3>
