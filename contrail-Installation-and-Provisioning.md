# Installation and Provisioning Roles

This section describes how to install the Contrail Controller software on multiple servers and run the provisioning roles on multiple servers.

## Installation Overview

The Contrail Controller is typically installed on multiple servers. The base software image is installed on all servers to be used, then provisioning scripts are run that launch role-based components of the software.

The roles used for the installed system include:

    cfgm — Runs Contrail configuration manager (config-node)
    collector — Runs monitoring and analytics services
    compute — Runs vRouter service and launches tenant virtual machines (VMs)
    control — Runs the control plane service
    database — Runs analytics and configuration database services
    openstack — Runs OpenStack services such as Nova, Quantum, and the like
    webui — Runs the administrator web-based user interface service

The roles are run on multiple servers in an operating installation. A single node can have multiple roles. 

## Installing the Contrail Packages, Part One (CentOS or Ubuntu)

This procedure includes instructions for installing Contrail for either a CentOS-based system or an Ubuntu-based system. In each step, be sure to follow the instructions for your operating system type.

Contrail packages are provided in an RPM file with the format: contrail-install-packages-x.x-xxx~openstack_version.el6.noarch.rpm,  where  xx-xxx~openstack_version ​ represents the release number, build number, and OpenStack common version name (such as Havana or Icehouse) for the included Contrail install packages.

If you already have a compatible operating system installed, you can choose to copy only the Contrail packages after the base operating system installation is complete. The base operating system can be installed using netboot or a USB, using installation instructions for that operating system.
Ubuntu Systems

Contrail packages for Ubuntu are provided ​only as packages in a Debian file of the format: contrail-install-packages-1.xx-xxx~openstack_version_all.deb, where xx-xxx~openstack_version represents the release number, build number, and OpenStack common version name (such as Havana or Icehouse) for the included Contrail install packages.

It is expected that you already have a compatible Ubuntu operating system installed, such as Ubuntu 12.04.3 LTS, kernel version - 3.13.0-34 generic before installing contrail packages.

Note: the stock kernel version as part of 12.04.3 or 12.04.4 LTS is older than 3.13.0-34. In such cases, the following Fabric task can be used to upgrade the kernel version to 3.13.0-34 in all nodes.

    cd /opt/contrail/utils; fab upgrade_kernel_all

For more detail refer to section: Installing the Contrail Packages, Part Two.
## Installing Contrail Packages for CentOS or Ubuntu

This procedure provides instructions for installing Contrail packages onto either a CentOS-based system or an Ubuntu-based system.

    Ensure that a compatible base operating system has been installed, using the installation instructions for that system.
    Download the appropriate Contrail install packages file: 
 
    CentOS: contrail-install-packages-1.xx-xxx~openstack_version.el6.noarch.rpm
    Ubuntu: contrail-install-packages-1.xx-xxx~openstack_version_all.deb
    Copy the downloaded Contrail install package file to /tmp directory on the first config node in your cluster.

    CentOS: scp <id@server>:/path/to/contrail-install-packages-1.x-xxx~openstack_version.el6.noarch.rpm /tmp
    Ubuntu: scp <id@server>:/path/to/contrail-install-packages-1.xx-xxx~openstack_version_all.deb /tmp  

   ###  Install the Contrail packages:

    CentOS:yum --disablerepo=* localinstall /tmp/contrail-install-packages-1.x-xxx~openstack_version.el6.noarch
    Ubuntu:dpkg -i /tmp/contrail-install-packages-1.xx-xxx~openstack_version_all.deb 

    Run the setup.sh script. This step will create the Contrail packages repository as well as the Fabric utilities (located in /opt/contrail/utils ) needed for provisioning:

    cd /opt/contrail/contrail_packages;   ./setup.sh  

    Populate the testbed.py definitions file, see Populating the Testbed Definitions File. 

Note: As of Contrail Release 1.10, the Apache ZooKeeper resides on the database node. Because a ZooKeeper ensemble operates most effectively with an uneven number of nodes, it is required to have an uneven number (3, 5, 7, and so on) of database nodes in a Contrail system.
Populating the Testbed Definitions File

You populate a testbed definitions file, /opt/contrail/utils/fabfile/testbeds/testbed.py, with parameters specific to your system, then run the fab commands  as instructed in section: Installing the Contrail Packages, Part Two, to launch the role-based installation and provisioning tasks.

You can view example testbed files on any node in the controller at:

    /opt/contrail/utils/fabfile/testbeds/testbed_multibox_example.py for a multiple server system
    /opt/contrail/utils/fabfile/testbeds/testbed_singlebox_example.py for a single server system

For a list of all available Fabric commands, refer to the file /opt/contrail/utils/README.fabric​

To define the following parameters within the testbed.py file:

    Provide host strings for the nodes in the cluster. Replace the addresses shown in the example with the actual IP addresses of the hosts in your system.

    host1 = 'root@1.1.1.1'

    host2 = 'root@1.1.1.2'

    host3 = 'root@1.1.1.3'

    host4 = 'root@1.1.1.4'

    host5 = 'root@1.1.1.5'
    Define external routers (MX Series routers and the like) to which the virtual network controller control nodes will be peered.

    ext_routers = [('mx1', '1.1.1.253'), ('mx2', '1.1.1.252')]

    If there are no external routers, define

    ext_routers = [ ]
    Provide the BGP autonomous system number.
        router_asn = 64512
        	

        Note: The default ASN 64512 is a private ASN number. A private ASN should be used if an AS is only required to communicate via BGP with a single provider. As the routing policy between the AS and the provider will not be visible in the Internet, a private ASN can be used for this purpose. IANA has reserved AS 64512 through to AS 65535 to be used as private ASNs. If these circumstances do not apply, you cannot use the default or any other private ASN number.
    Define the host on which the Fabric tasks will be invoked. Replace the address shown in the example with the actual IP address of the host in your system.

    host_build = 'user@10.10.10.10'
    Define which hosts will operate with which roles.

    For multinode setups:

    env.roledefs = {
         'all': [host1, host2, host3, host4, host5],
         ‘database’: [host1, host2, host3], 
         'cfgm': [host1, host2],
         'control': [host1, host2],
         'compute': [host4, host5],
         'collector': [host1, host2, host3],
         'webui': [host1],
         'build': [host_build], 
    }

    For single node all-in-one setups:

    env.roledefs = {
         'all': [host1],
         ‘database’: [host1], 
         'cfgm': [host1],
         'control': [host1],
         'compute': [host1],
         'collector': [host1],
         'webui': [host1],
         'build': [host_build],
    }

    Define password credentials for each of the hosts.

    env.password = 'secret' # Required only for releases prior to 1.10

    env.passwords = { 
        host1: 'secret', 
        host2: 'secret', 
        host3: 'secret', 
        host4: 'secret', 
        host5: 'secret', 
    }

    	

    Note: Ensure both env.password and env.passwords are set for releases  prior to 1.10.
    	

    Note: Set appropriate permissions for the testbed.py file because it contains host credentials.

If your system servers and nodes have multiple interfaces, refer to “Multiple Interface Support” for information about setting up the testbed.py for your system.

To deploy the Contrail High Availabllity cluster, refer to “High Availability Support” for information about setting up the testbed.py for your system.​

To deploy with an existing Openstack, refer to Deploying Contrail with an Existing OpenStack: Testbed.py Definitions for testbed.py definitions.

When finished, continue on to Installing the Contrail Packages, Part Two.