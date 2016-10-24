# Introduction
Most deployments want to take backup of Contrail Config Database and be able to restore it another node if need arises. The below procedure can be used to backup/restore contrail database except the Contrail Analytics keyspace.

# Assumptions
    s1, s2, s3 -- Existing nodes playing config/analytics/database roles
    s4, s5, s6 -- New nodes intended to play Config+Control+ConfigDB role


## 1 Drop the 'ContrailAnalytics | ContrailAnalyticsCql' keyspace from the Database nodes (OPTIONAL)
Note: This step is needed only if you have single database for Config and Analytics. 

    For releases >= 3.0, the analytics key-space name is ContrailAnalyticsCql, older releases use the name
    ContrailAnalytics

        fab -H <user@s1> -- "echo 'drop keyspace \"ContrailAnalyticsCql\";' > /tmp/cassandra_commands_file"
        fab -H <user@s1> -- "cqlsh <s1_control_ip> 9160 -f /tmp/cassandra_commands_file"
        fab -H <user@s1>,<user@s2>,<user@s3> -- "rm -rf /var/lib/cassandra/data/ContrailAnalyticsCql"

## 2. Backup Config keyspace 

2.1 Populate existing testbed.py with following backup information

        backup_node="root@x.y.x.z"
        cassandra_backup="custom"
        backup_db_path = ["/root/"]
        skip_keyspace=["DISCOVERY_SERVER", "useragent", "system_auth", "system_distributed", "system_traces",  "system", "ContrailAnalyticsCql"]
        Populate ‘backup’ role in env.roledefs with backup_node 
        set root password for the backup_node in env.password

2.2 Populate existing testbed.py with the parameters required for separate database and ssd dir locations

       ssd_data_dir = '<commit-logs-partition>/commit_logs_data'
       database_dir = '<cassandra-data-partition>/cassandra’

2.3 Backup the config keyspace from the old database nodes to backup_node

        fab stop_cfgm 
        fab backup_zookeeper_data
        fab backup_cassandra_db
        fab stop_database

## 3. Restore Config Database to New Database nodes

3.1 Rename the backed up data dir to new servers host names in the backup node

        BACKUP_NODE# cd /root
        BACKUP_NODE# mv OLD_DB1_HOSTNAME_DIR/ NEW_DB1_HOSTNAME_DIR/
        BACKUP_NODE# mv OLD_DB2_HOSTNAME_DIR/ NEW_DB2_HOSTNAME_DIR/
        BACKUP_NODE# mv OLD_DB3_HOSTNAME_DIR/ NEW_DB3_HOSTNAME_DIR/

3.2 Populate new testbed.py with following information,

        ssd_data_dir = '<commit-logs-partition>/commit_logs_data'
        database_dir = '<cassandra-data-partition>/cassandra’
        env.roledefs with new servers [<user@s4>,<user@s5>,<user@s6>] as 'cfgm', 'control', 'webui' roles.

3.2 Restore the config DB from the backup node to new servers

        fab restore_zookeeper_data
        fab restore_cassandra_db

3.3 Repair Cassandra inconsistent tables

        fab verify_database
        fab -R database -- "nodetool repair"
        Verify Cassandra cluster using node tool status
        fab -R database -- "nodetool status"
