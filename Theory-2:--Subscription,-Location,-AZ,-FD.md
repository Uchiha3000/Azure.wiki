# Cloud-Architecture wiki Part 1 for Azure

## Q. What is subscription in Azure?
**Ans:** A subscription in Azure is equivalent to tenancy in OCI. An Azure subscription is a logical container that holds your Azure resources, like virtual machines and databases, and serves as a single billing unit for all the services within it. 

## Q. What is location in Azure?
**Ans:** A location in Azure is equivalent to region in OCI. A location is a physical location where a cloud provider operates multiple data centers to offer services

## Q. What is virtual machine?
**Ans:** In Azure Virtual Machine is similar to instance in OCI. A virtual machine in Azure cloud computing is a virtual server that runs your applications in a Azure cloud providers data center.

## Q. What is Availability Zone?
**Ans:** It is equivalent to the Availability Domain of OCI. Availability Zones are separated groups of datacenters within a region. Each availability zone has independent power, cooling, and networking infrastructure, so that if one zone experiences an outage, then regional services, capacity, and high availability are supported by the remaining zones. 

## Q. What is Fault Domain?
**Ans:** In a data center all rooms have the same setup of Servers, now what is the purpose of this same set up in every room, for example a application is distributed to multiple servers in a data center, if there is some hardware failure of a server in one room, they can switch that to the other server on a different floor in the same data center so that the application won't be down. This is fault domain. 