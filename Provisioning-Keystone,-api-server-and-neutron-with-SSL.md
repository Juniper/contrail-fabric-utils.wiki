# Introduction
Provisioning keystone, api-server and neutron with SSL through contrail-fabric-utils. This is achieved by
configuring keystone with native SSL and api-server/neutron through SSL termination using Haproxy.

# Knobs in testbed.py
1. env.keystone section in testbed.py is populated with auth_protocol as 'https' to enable keystone SSL
        
        env.keystone = {
            'auth_protocol'   : 'https'
        }
2. env.cfgm section ins testbed.py is populated with auth_protocol as 'https' to enable api-server/neutron SSL

        env.cfgm = {
            'auth_protocol'   : 'https'
        }
