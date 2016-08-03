3.3 python provision_database_node.py --api_server_ip <api-server-ip> --host_name <new_db_name> --host_ip <new_db_ip> --oper add --admin_user admin --admin_password admin --admin_tenant_name admin

5.1 python provision_analytics_node.py --api_server_ip <api-server-ip> --host_name <new_db_name> --host_ip <new_db_ip> --oper add --admin_user admin --admin_password admin --admin_tenant_name admin

8.1 python provision_database_node.py --api_server_ip <api-server-ip> --host_name <old_db_name> --host_ip <old_db_ip> --oper del --admin_user admin --admin_password admin --admin_tenant_name admin

8.2 python provision_analytics_node.py --api_server_ip <api-server-ip> --host_name <old_db_name> --host_ip <old_db_ip> --oper del --admin_user admin --admin_password admin --admin_tenant_name admin