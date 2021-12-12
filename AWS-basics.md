# VPC
* Virtual space which you can launch your virtual instance
* Logically isolated portion of the AWS cloud within a region

# Subnet
* Subnets are created within AZs which is a independent data center owned by Amazon

# Route table
* it is used to configure vpc router so that it sends data to correct location
* it is assigned to a subnet 
* the table stores address blocks
* Registering address blocks in witch all subnets are created, access will be routed internally.
* Registering blocks like "0.0.0.0/0", if destination address is not within the range listed above. the router will route the traffic to Internet gateway

# Internet gateway
* Internet gateway is used to connect to the Internet

# EC2
* EC2 is a virtual server in different availability zone in a rigion
* You can launch EC2 instance on your subnet
