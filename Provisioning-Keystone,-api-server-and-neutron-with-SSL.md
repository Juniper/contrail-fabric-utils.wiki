# Introduction
Provisioning keystone, api-server and neutron with SSL through contrail-fabric-utils. This is achieved by
configuring keystone with native SSL and api-server/neutron through SSL termination using Haproxy.

# Knobs in testbed.py
env.keystone section ins testbed.py is populated with auth_protocol as 'https' to enable keystone SSL
env.cfgm section ins testbed.py is populated with auth_protocol as 'https' to enable api-server/neutron SSL

    env.keystone = {
        'auth_protocol'   : 'https'
    }

