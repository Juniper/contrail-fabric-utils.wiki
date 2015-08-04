# Contrail Provisioning using TGZ files

TGZ files contains list of packages required for contrail installation. They're available in two flavors, either complete or witout openstack solution.

##### contrail-cloud TGZ: (Complete Contrail Solution)
This TGZ includes TGZ files which in turn contains packages required for contrail cloud installation, basically a complete version of contrail installation

##### contrail-networking TGZ: (Without Contrail-Openstack)
This is similar to contrail-cloud TGZ except that it does not contain openstack related packages and contrail installation will openstack packages
either pre-installed by users or retrieves openstack packages from repos configured by users.


#### Contrail Repos:
Contrail installation presumes all required contrail packages are available during contrail installation.
Contrail provides contrail-fabric-utils packages which can also create local contrail repos using these TGZ files. Alternatively, user can host a central repo with these TGZ files and use them across their nodes.

#### Provisioning and Local Repo Configuration:
Provisioning of contrail components includes below steps

1. Contrail fabric utils installation

2. Testbed configuration

3. Install contrail-installer-packages in all nodes

4. Install Contrail packages

5. Setup contrail roles

##### Contrail-fabric-utils
contrail-fabric-utils package provides necessary scripts to install and provision contrail components. contrail-fabric-utils is contained in contrail-installer-packages.

###### Install contrail-installer-packages

Contrail-installer-packages contains contrail-fabric-utils packages plus third party packages needed for contrail-fabric-utils installation and local repo creation

1. Most recommended way to start contrail installation is to reimage nodes where you're planning to install contrail components. Also do not perform "apt-get upgrade" or "yum upgrade". This will ensure no package dependency issues during installation.

2. Copy contrail-installer-packages to the first node in the cluster. If your installation just involves a single node, contrail-installer-packages can be copied to the single node.

3. Install contrail-installer-packages

   3.1 Ubuntu: 

           dpkg -i /path/to/contrail-installer-packages_\<release\>-\<build-id\>~\<contrail-sku\>_all.deb

   3.2 Redhat/Centos:

           yum localinstall /path/to/contrail-installer-packages-\<release\>-\<build-id\>~\<contrail-sku\>.\<arch\>.rpm

4. Execute /opt/contrail/contrail-installer-packages/setup.sh. setup.sh will create a local repo containing packages required for contrail-fabric-utils and local repo creation as well as installation of contrail-fabric-utils.

###### Testbed configuration
contrail-installer-packages installation followed by setup.sh execution would have installed python-fabric plus contrail-fabric-utils and other dependent packages. Now a testbed.py needs to be configured so contrail compoenents can be installed/provisioned in given nodes based on its roles.

1. Create /opt/contrail/utils/fabfile/testbeds/testbed.py. Please refer to Contrail Wiki on testbed.py configuration

2. Ensure below command is executed in all nodes. This is just to ensure if testbed.py is correctly populated.

        fab all_command:"uname -r"

###### Install contrail-installer-packages in all nodes
As said in previous section, contrail-installer-packages provides packages needed to create local repos and contrail-fabric-utils. So contrail-installer-packages needs to installed in all nodes.
Since contrail-fabric-utils is configured in the first node of the cluster, we can use fab task to install contrail-isntaller-packages in all nodes.

Ubuntu:

        fab install_pkg_all:/path/to/contrail-installer-packages.deb

Redhat/Centos:

        fab install_pkg_all:/path/to/contrail-installer-packages.rpm

Note:

To Execute above command on a specific node:

    fab install_pkg_node:/path/to/contrail-installer-packages.deb,<host-id>

host-id = username@IP-ADDRESS-of-Node


###### Install Contrail packages

Contrail installation and provisioning is carried using fab tasks. A proper configuration of testbed.py would help execute fab tasks as expected.

Execute below command to install contrail components based on its roles defined in testbed.py

    fab install_contrail:/path/to/contrail-cloud.tgz

Above fab task will mount the tgz into a local directory under /opt/contrail and configure it as a local repo to install packages.

Note:

If user preferred a central repo, such repo should have been configured and necessary repos are enabled before above fab task. In such a central repo case, execute below command.

    fab install_contrail


###### Setup contrail roles

Execute below fab task to setup the nodes based on its roles

    fab setup_all





Note:

This wiki just explains provisioning in when using TGZ. However we suggest to go through our TechWiki to acquire further knowledge on provisioning.










