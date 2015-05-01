# Installation and Provisioning Roles

This section describes how to install the Contrail Controller software on multiple servers and run the provisioning roles on multiple servers.

## Installation Overview

The Contrail Controller is typically installed on multiple servers. The base software image is installed on all servers to be used, then provisioning scripts are run that launch role-based components of the software.

The roles used for the installed system include:

    cfgm—Runs Contrail configuration manager (config-node)
    collector—Runs monitoring and analytics services
    compute—Runs vRouter service and launches tenant virtual machines (VMs)
    control—Runs the control plane service
    database—Runs analytics and configuration database services
    openstack—Runs OpenStack services such as Nova, Quantum, and the like
    webui—Runs the administrator web-based user interface service

The roles are run on multiple servers in an operating installation. A single node can have multiple roles. 