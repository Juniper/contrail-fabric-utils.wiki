# Introduction
Managing separate Cassandra database for config and analytics DB's

    Analytics DB Requirements/Recommendations
    It is strongly recommended that cassandra commit logs and cassandra data be on different disks. Recommendation follows,
    Two separate local disks - one for commit logs and one for data; they can be set in testbed.py in the following parameters so the fab scripts will do the provisioning appropriately
        database_dir = '<cassandra-data-partition>/cassandra’
        ssd_data_dir = '<commit-logs-partition>/commit_logs_data'
        Example : 
            database_dir = '/var/lib/cassandra/mydata'
            ssd_data_dir = '/var/lib/cassandra/commit_logs_data'


    Assumptions:
    s1, s2, s3 -- Existing nodes playing config/analytics/database roles
    s4, s5, s6 -- New nodes indented to play analytics and database roles.

## 1. Installation
1.1 Install 3 new servers with base OS same s4, s5, s6

1.2 Install database and analytics packages in new servers

        fab install_pkg_node:<contrail-install-packages>,<user@s4>,<user@s5>,<user@s6>
        fab create_install_repo:<user@s4>,<user@s5>,<user@s6>
        fab install_database_node:<user@s4>,<user@s5>,<user@s6>
        fab install_collector_node:<user@s4>,<user@s5>,<user@s6>

## 2. Backup analytics keyspace (OPTIONAL)
2.1 Populate testbed.py with following backup information

        backup_node="root@x.y.x.z"
        cassandra_backup="custom"
        backup_db_path = ["/root/ "]
        skip_keyspace=["confid_db_uuid", "svc_monitor_keyspace", "to_bgp_keyspace", "DISCOVERY_SERVER",  "dm_keyspace", "useragent", "", system_auth", "system_distributed", "system_traces",  "system"]  # Skip all existing keyspaces except ContrailAnalytics
        Populate ‘backup’ role in env.roledefs with backup_node 
        set root password for the backup_node in env.password

2.2 Backup the analytics keyspace from the old database nodes to new servers

        fab restore_cassandra_db

## 3. Edit testbed.py

## 4. Provision Database for analytics DB
4.1 Provision database services in new servers

        fab setup_database_node:<user@s4>,<user@s5>,<user@s6>

4.1 Add new database nodes in the config DB

        fab prov_database_node:<user@s4>,<user@s5>,<user@s6>

## 5. Restore analytics keyspace to new database nodes(s4, s5, s6) (OPTIONAL)
5.1 Rename the backed up data dir to new servers host names in the backup node

        BACKUP_NODE# cd /root
        BACKUP_NODE# mv OLD_DB1_HOSTNAME_DIR/ NEW_DB1_HOSTNAME_DIR/
        BACKUP_NODE# mv OLD_DB2_HOSTNAME_DIR/ NEW_DB2_HOSTNAME_DIR/
        BACKUP_NODE# mv OLD_DB3_HOSTNAME_DIR/ NEW_DB3_HOSTNAME_DIR/

5.2 Restore the analytics keyspace from the backup node to new servers

        fab restore_cassandra_db

## 6. Provision Analytics

6.1 Provision analytics services in new servers

        fab setup_collector_node:<user@s4>,<user@s5>,<user@s6>

6.2 Add new analytics nodes in the config DB

        fab prov_analytics_node:<user@s4>,<user@s5>,<user@s6>

## 3. Set haproxy collector backend server ip's to new nodes and restart haproxy service

        fab fixup_restart_haproxy_in_collector

## 5. Stop analytics services in old analytics  nodes

        fab stop_collector_node:<user@s1>,<user@s2>,<user@s3>

## 6. Remove old nodes information from the config DB
6.1 Remove old database nodes from the config DB

        fab prov_database_node:<user@s1>,<user@s2>,<user@s3>,oper=del

6.2 Remove old analytics nodes from the config DB

        fab prov_analytics_node:<user@s1>,<user@s2>,<user@s3>,oper=del

## 7. Restart contrail services
7.1 Restart contrail config services, including neutron service

        fab restart_cfgm

7.2 Restart contrail webui services

        fab restart_webui

## Conclusion
After executing the above steps, the config services will use the existing Cassandra provisioned in servers (s1, s2, s3)
and analytics service will use the Cassandra provisioned in the new servers( s4, s5, s6)