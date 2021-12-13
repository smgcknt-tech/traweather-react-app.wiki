# VPC
* Virtual space which you can launch your virtual instance
* Logically isolated portion of the AWS cloud within a region

## Multiple VPC
* Each vpc has a different block of IP address in which each subnet has a specific IP address 

## CIDR
* This acronym stands for Classless Inter Domain Routing

## Tenancy
* Multi tenancy means your vpc is in non-dedicated server.
* You can choose dedicated server, but it costs more than multi tenancy

# Subnet
* Subnets are created within AZs which is a independent data center owned by Amazon

## Public subnet
* Instance on public subnet will have public ip address
* You can use IGW directly to access Internet

## Network ACL 
* NACL applies at subnet level
* NACL restricts traffic that comes in or out from subnet

## Private subnet
* Instance on private subnet will not have private IP address
* You can't use IGW directly

# Route table
* it is used to configure vpc router so that it sends data to correct location
* it is assigned to a subnet 
* the table stores address blocks
* Registering address blocks in witch all subnets are created, access will be routed internally.
* Registering blocks like "0.0.0.0/0", if destination address is not within the range listed above. the router will route the traffic to Internet gateway

# Internet gateway
* Internet gateway is used to connect to the Internet

# EC2 instance
* EC2 is a virtual server in different availability zone in a region
* You can launch EC2 instance on your subnet

## Security Groups
* SG applies at the instance level to single or multiple instances to control traffic that we allow to reach or leave from the instance
* You can add instances into same SG over multiple subnet.

# IAM
* IAM user is an entity that represents a person or service
* IAM can be attached to service
* Policy define permission
* roles are assumed by trusted entities and can be used for delegation







